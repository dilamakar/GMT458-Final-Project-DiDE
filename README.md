# DiDE: A Faster Event Feed for the Citizen Map

**GMT 458 Web GIS · Final Assignment: Extending an Openly Available Geospatial Project**
Dilanur Makar · 2210674005 · Hacettepe University, Department of Geomatics Engineering

| | |
|---|---|
| Live (HTTPS) | **https://3-76-170-24.sslip.io** |
| Repository | https://github.com/dilamakar/GMT458-Final-Project-DiDE |
| Pull request to DiDE | https://github.com/banbar/GMT458-Final-Project-DiDE/pull/3 |
| Docker images | `ghcr.io/dilamakar/dide:latest`, `ghcr.io/dilamakar/dide-postgis:17` |
| CI/CD | [GitHub Actions](https://github.com/dilamakar/GMT458-Final-Project-DiDE/actions) |
| Original DiDE documentation | [docs/DiDe-README.md](docs/DiDe-README.md) |

![Live DiDE map over HTTPS](images/ss/01-live-map.png)

---

## Contents

1. [Repository layout](#1-repository-layout)
2. [Contribution and motivation](#2-contribution-and-motivation)
3. [Performance testing with JMeter](#3-performance-testing-with-jmeter)
4. [Docker image](#4-docker-image)
5. [Deployment on AWS with HTTPS](#5-deployment-on-aws-with-https)
6. [CI/CD with GitHub Actions](#6-cicd-with-github-actions)
7. [AI usage](#7-ai-usage)
8. [Pull request](#8-pull-request)
9. [References](#references)

---

## 1. Repository layout

The fork keeps the DiDE structure and adds the folders below. Everything I added is listed;
the rest is the original project.

```
.github/workflows/ci-cd.yml   CI/CD pipeline (tests → images → deploy)
lib/eventFeed.js              the new event feed module (cache, ETag, triggers, bbox)
index.js                      /api/events_all rewritten to use lib/eventFeed.js
test/unit/                    13 unit tests (no database)
test/integration/             14 integration tests (real PostGIS, real server)
Dockerfile, .dockerignore     web application image
docker/db/Dockerfile          PostgreSQL 17 + PostGIS 3 image (amd64 + arm64)
docker-compose.app.yml        app + database stack, "demo" profile with sample data
deploy/                       Caddy (HTTPS) override and server setup script
perf/jmeter/citizen_map.jmx   JMeter test plan
perf/run_benchmarks.sh        runs the before/after test matrix
perf/results/                 JMeter results (summary + HTML dashboards)
perf/seed/seed_events.sql     synthetic events for demos and load tests
docs/event-feed-cache.md      technical description of the contribution
images/ss/                    screenshots used in this report
```

## 2. Contribution and motivation

### 2.1 The problem

DiDE is a participatory GIS: citizens look at the map, experts add point events, supervisors
manage the data. Platforms built on volunteered geographic information are read by many more
people than the ones who contribute (Goodchild, 2007), so the map's read path has to scale.

In DiDE the map is filled by one endpoint, `GET /api/events_all`. The previous group's Artillery
test, which is already in the repository (`Artillery-Analysis/outputs/citizen-5000.json`), shows
that this endpoint is the bottleneck. With 5,000 virtual citizens:

| `/api/events_all` (Artillery, previous group) | Value |
|---|---|
| mean response time | 13.4 s |
| median response time | 12.7 s |
| HTTP 500 responses | 775 |
| data downloaded in the whole test | 4.8 GB |

Reading the handler showed why. On **every** call it:

1. ran an `UPDATE` on the event table (the time-dependent expiry sweep), even when nothing had expired,
2. selected **all** active events, with a join and a correlated `EXISTS` for every row,
3. for visitors, removed restricted events in JavaScript *after* reading them from the database,
4. serialised and gzipped the whole list again, with `zlib.gzipSync`, which blocks Node's event loop.

The result does not change until someone writes to `event`, `event_type` or `agrees`, so the
server was repeating the same expensive work for an identical answer.

While reading the code I also found three small problems in the upstream repository, which the
pull request fixes: unresolved merge-conflict markers in `README.md`, the `mime-types` package
being required by `index.js` but missing from `package.json`, and a documented sample password
(`12345Aa`) that the database's own password policy rejects.

### 2.2 What I added

The idea comes from the Web's architecture: responses should be cacheable and clients should be
able to ask "has this changed?" instead of downloading it again (Fielding & Taylor, 2002), and a
cache is only useful if it is invalidated correctly (Wang, 1999). The hard part in DiDE is the
invalidation, because events are written by the API, by the QField ingest loop, by the expiry
sweep, by other Node workers and sometimes by hand in pgAdmin.

| Piece | What it does |
|---|---|
| **Change triggers + LISTEN/NOTIFY** | Statement-level triggers on `event`, `event_type` and `agrees` call `pg_notify` when at least one row really changed. Each Node process listens and keeps a data version. NOTIFY is only delivered after `COMMIT` and takes no row lock, so it cannot block or deadlock writers, and it sees every writer listed above. |
| **ETag + 304 Not Modified** | Every feed response has a weak ETag made from the data version, the viewer and the bbox. If the browser sends the same tag back, the server answers 304 before running the query. Logged-in users get their own tags because their rows contain `is_mine` and `i_agreed`. |
| **Shared visitor cache** | The anonymous feed is built once per data version (JSON + gzip) and sent as bytes to every visitor. When the version changes, concurrent requests share one query (single flight). |
| **Visitor filter in SQL** | Restricted events are filtered in the `WHERE` clause, so they never leave the database. |
| **Throttled expiry sweep** | On reads the expiry `UPDATE` runs at most every 15 s instead of on every request. |
| **`bbox` parameter** | `?bbox=minLng,minLat,maxLng,maxLat` returns only events in a rectangle, using the GIST (R-tree) index on `event.geom` (Guttman, 1984). |
| **`FEED_CACHE=false`** | Turns everything off and restores the original behaviour. |

The JSON the frontend receives is exactly the same as before, so no frontend change was needed:
`fetch()` uses the browser's HTTP cache, so returning visitors automatically send `If-None-Match`.

Before writing the cache I first tried keeping the version in a one-row table that every trigger
updated. I dropped that design because two transactions that update events in a different order
could deadlock on that row. LISTEN/NOTIFY has no such lock.

The full description, configuration and trade-offs are in
[docs/event-feed-cache.md](docs/event-feed-cache.md).

### 2.3 Tests

DiDE had no tests (`npm test` only printed "No tests specified"). I added:

- **13 unit tests** for `lib/eventFeed.js`: bbox parsing, ETag matching, LRU cache, single flight,
  throttling, version handling, SQL injection guard.
- **14 integration tests** that create a temporary PostGIS database, load the official schema,
  start the real server twice (cache on and off) and call it over HTTP. They check that visitors
  never see restricted events or personal fields, that both modes return **identical rows**, that
  304s work, that inserts, deactivations and agreements invalidate the cache, that an `UPDATE`
  touching no rows does not, that bbox and expiry work, and that the triggers exist.

![Tests passing locally](images/ss/02-tests.png)

## 3. Performance testing with JMeter

### 3.1 Test plan

`perf/jmeter/citizen_map.jmx` simulates citizens opening the map. One iteration is one page
visit: `GET /api/config`, `GET /api/events_all`, `GET /api/public/geom-tables`, then 0.5 s think
time. Requests send browser headers (gzip), a response assertion accepts 200 or 304, and an HTTP
Cache Manager plays the browser cache:

- **first visit** (`FRESH=true`): the cache is cleared on every iteration, so every request is a new visitor;
- **returning visitor** (`FRESH=false`): the cache keeps ETags and revalidates with `If-None-Match`.

Everything is set from the command line (`-JHOST`, `-JTHREADS`, `-JDURATION` …), so the same
plan runs against localhost or the live HTTPS server.

![JMeter test plan](images/ss/03-jmeter-plan.png)

### 3.2 Method

`perf/run_benchmarks.sh` runs a 12-run matrix: **1,000 / 10,000 / 50,000 events** (60 % public),
**upstream DiDE** (commit `6606e85`) vs **this fork**, **first visit** vs **returning visitor**.
Each run uses 100 concurrent threads for 60 s (10 s ramp-up). Both servers use the same database
(PostgreSQL 17 + PostGIS 3 in Docker), the same `.env` and the same machine (Node 25),
and only one server runs at a time. Data come from `perf/seed/seed_events.sql`.

### 3.3 Results

`/api/events_all` only; "Pages/s" is completed map loads per second.

| Events | Visitor | Version | Pages/s | Median | p95 | p99 | 304 share | Errors | MB received per page |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| 1,000 | first visit | upstream | 59.6 | 18 ms | 49 ms | 107 ms | 0% | 0 | 0.02 |
| 1,000 | first visit | **this fork** | 60.7 | 3 ms | 5 ms | 9 ms | 0% | 0 | 0.02 |
| 1,000 | returning | upstream | 59.1 | 28 ms | 61 ms | 284 ms | 0% | 0 | 0.02 |
| 1,000 | returning | **this fork** | 60.9 | 1 ms | 3 ms | 7 ms | 95% | 0 | 0.00 |
| 10,000 | first visit | upstream | 13.7 | 2.9 s | 4.1 s | 5.0 s | 0% | 0 | 0.24 |
| 10,000 | first visit | **this fork** | 60.1 | 11 ms | 22 ms | 41 ms | 0% | 0 | 0.23 |
| 10,000 | returning | upstream | 13.7 | 4.3 s | 5.3 s | 5.7 s | 0% | 0 | 0.25 |
| 10,000 | returning | **this fork** | 60.9 | 1 ms | 7 ms | 16 ms | 95% | 0 | 0.01 |
| 50,000 | first visit | upstream | 3.6 | 14.0 s | 19.6 s | 20.3 s | 0% | 142 | 1.04 |
| 50,000 | first visit | **this fork** | 56.3 | 42 ms | 385 ms | 833 ms | 0% | 0 | 1.15 |
| 50,000 | returning | upstream | 3.2 | 13.7 s | 24.5 s | 27.3 s | 0% | 157 | 0.90 |
| 50,000 | returning | **this fork** | 60.8 | 1 ms | 3 ms | 42 ms | 96% | 0 | 0.04 |

What the numbers show:

- **The upstream feed does not scale with the data.** Its median grows from 18 ms (1,000 events)
  to 2.9 s (10,000) and 14.0 s (50,000), and at 50,000 events the server completes only
  3.2–3.6 map loads per second. It also fails: 142 and 157 requests returned HTTP 500
  because no database connection became free in time (`timeout exceeded when trying to
  connect` in the server log). This is the same failure the previous Artillery test recorded.
- **With the cache the median stays in milliseconds at every size** (42 ms for first visits and
  1 ms for returning visitors at 50,000 events), throughput rises from 3.6 to 56.3 map loads
  per second for first visits (×16) and from 3.2 to 60.8 for returning visitors (×19), and there
  are **no errors**.
- **Returning visitors get 304s.** 95–96 % of their feed requests were answered with
  "304 Not Modified" and no body, so per page they downloaded about 0.04 MB instead of
  about 1.1 MB at 50,000 events.
- **First visits still download the full feed** (the same ~1.1 MB gzip body), but it is built
  once and copied from memory instead of being queried, serialised and compressed per request.
  Their p95/p99 (385/833 ms) are mostly the time to send 1.1 MB to 100 clients at once.
- With 100 threads and 0.5 s think time the test cannot exceed roughly 60–65 map loads per
  second, so at 1,000 events both versions reach that ceiling; the difference there is latency
  (18 ms → 3 ms).
- In the "over time" chart the only peak of this fork (about 100 ms) is at the start, while the
  100 threads ramp up and every client still downloads the feed once; after that the feed is
  answered in about 1 ms for the rest of the run.

![Feed median response time, before and after](images/ss/04-jmeter-median.png)

![JMeter dashboard – upstream, 50,000 events](images/ss/05-jmeter-baseline-50k.png)

![JMeter dashboard – this fork, 50,000 events](images/ss/06-jmeter-feedcache-50k.png)

![Response times over time – upstream vs this fork, 50,000 events](images/ss/07-jmeter-over-time.png)

The HTML dashboards for all 12 runs are in `perf/results/reports/` (open `index.html`), the raw
numbers in `perf/results/summary.csv`.

### 3.4 Live server

The same plan was also run against the deployed HTTPS server (50 threads, 60 s, returning visitors, from Ankara to the server in Frankfurt: median 51 ms, of which about 46 ms is network round trip; 94 % 304 responses; 0 errors).

![JMeter against the live HTTPS server](images/ss/08-jmeter-live.png)

## 4. Docker image

Two images are built by CI for **linux/amd64 and linux/arm64** and published on GitHub Container
Registry:

| Image | Contents |
|---|---|
| `ghcr.io/dilamakar/dide:latest` | Node 22 slim, production dependencies, runs as the non-root `node` user, `HEALTHCHECK` on `/health`, uploads on a volume |
| `ghcr.io/dilamakar/dide-postgis:17` | `postgres:17` + PostGIS 3. The official `postgis/postgis` image is published for amd64 only; this one also runs natively on ARM computers, so every peer can test the project at full speed |

To test it, only Docker is needed:

```bash
git clone https://github.com/dilamakar/GMT458-Final-Project-DiDE.git
cd GMT458-Final-Project-DiDE
docker compose -f docker-compose.app.yml --profile demo up -d
# open http://localhost:3000
```

The database schema (`docs/initial_setup/1_database_tables.sql`) is loaded automatically on the
first start. The `demo` profile adds 5 event types, 500 events inside the Hacettepe boundary and
8 test users: `expert1` … `expert8`, password `Expert123.`. Without `--profile demo` the
installation is empty. Add `--build` to build the images locally instead of pulling them.

![Docker stack running](images/ss/09-docker.png)

![Images on GitHub Container Registry](images/ss/10-ghcr.png)

## 5. Deployment on AWS with HTTPS

| | |
|---|---|
| Server | AWS EC2 `t3.small` (2 vCPU, 2 GB RAM + 2 GB swap), Ubuntu 24.04, eu-central-1 (Frankfurt), Elastic IP |
| Stack | the same `docker-compose.app.yml` + `deploy/docker-compose.prod.yml` |
| HTTPS | Caddy reverse proxy, automatic **Let's Encrypt** certificate and renewal, HTTP → HTTPS redirect, HSTS |
| Address | `3-76-170-24.sslip.io`, a hostname that resolves to the server's IP, so a certificate can be issued without buying a domain |
| Open ports | 22 (key only), 80, 443; the app and database are not exposed |

HTTPS matters for data collection: browsers only give the page the device's GPS position
(`navigator.geolocation`) and camera in a secure context, so DiDE's "use my position" and photo
capture need HTTPS on phones.

`deploy/server-setup.sh` sets up a fresh server: it clones the repository, generates random
secrets into `/opt/dide/.env` (never committed) and starts the stack.

![Certificate and HTTPS response](images/ss/11-https.png)

The same page on a phone (location permission granted, map centred on the Beytepe campus):

<img src="images/ss/01b-live-map-phone.png" alt="Live map on a phone" width="300">

## 6. CI/CD with GitHub Actions

`.github/workflows/ci-cd.yml` has three jobs:

| Job | When | Steps |
|---|---|---|
| `test` | every push and pull request | PostGIS service container, `npm ci`, syntax check, unit + integration tests |
| `docker` | after `test` | multi-arch build of both images; on `main` push to GHCR, tagged `latest` and with the commit SHA |
| `deploy` | after `docker`, only on `main` and when the repository variable `DEPLOY_ENABLED` is `true` | SSH to the server, check out the commit, pull the images with that SHA, `docker compose up -d`, then a smoke test over HTTPS (`/health`, the feed and its ETag) |

The SSH key is a repository secret; the server address and domain are repository variables. The
deploy job is skipped on forks and pull requests, so the workflow is safe to merge into DiDE.

![CI/CD pipeline](images/ss/12-actions.png)

![Deploy job with HTTPS smoke test](images/ss/13-deploy.png)

## 7. AI usage

> **Note for the author:** this section must be written by me (max. one page) and has to include
> my own prompts. The table below lists the problems that came up and how they were solved, as a
> factual basis; the reflection and the prompt list are mine to add.

**Tool used:** an AI coding assistant (Claude, Anthropic) for reading the code base, writing
code and tests, and setting up Docker, CI/CD and the deployment. Every change was run, tested and
measured before it was committed.

**Errors that came up and how they were fixed**

| Problem | Cause | Fix |
|---|---|---|
| The official `postgis/postgis` image runs only under slow emulation on ARM computers | the image is published for amd64 only | built `docker/db/Dockerfile` (postgres:17 + PostGIS package) for amd64 and arm64 |
| Test users from the README could not be inserted | the database password policy rejects `12345Aa` | used `Expert123.` and documented it in the README |
| First cache design could deadlock | a one-row version table updated by triggers is locked until commit; two writers updating events in different order wait for each other | replaced it with `pg_notify` + `LISTEN`, which is transactional and lock-free |
| App container exited at start | `EMAIL_ENCRYPTION_KEY` default did not meet the app's key rules (letters and digits) | changed the demo default; production keys are generated on the server |
| Two integration tests failed | Express adds its own ETag to small bodies; upstream returns `is_mine = null` (not `false`) | corrected the test assumptions, kept upstream behaviour |
| JMeter "first visit" mode still produced 304s | `${__P(FRESH)}` is not evaluated inside a `boolProp` | changed it to `stringProp`; discarded the results and ran the matrix again |
| Some benchmark runs overlapped | `index.js` drains queued queries on shutdown, so the next server could not bind its port while the old one kept using CPU | the runner now waits for exit, checks the port owner, and all 12 runs were repeated |
| JMeter report folder error | parent folder did not exist | `mkdir -p` in the runner |
| JMeter ran out of memory at 50,000 events | 100 threads each kept the decoded multi-MB feed body in memory, so the load generator, not the server, became the limit | the feed sampler keeps only an MD5 of the body, JMeter gets a 4 GB heap; the matrix was run again |
| 1,000-event runs were slower than expected | they ran right after the 50,000-event runs, and the deleted rows were still in the table | the seed script now runs `VACUUM (ANALYZE)`; the 1,000-event runs were repeated |
| GitHub Actions warned about Node 20 | old action versions | moved to the Node 24 based majors |
| Demo map looked empty | the case-study boundary is the whole Ankara province, so 800 points were spread over 25,700 km² | optional `area=campus` in the seed script |

**My prompts and what I learned:** *(to be written by me)*

## 8. Pull request

Branch **`2210674005-events-feed-cache`** contains only the contribution (no report files):
the event feed module, tests, Docker files, CI/CD, the JMeter plan and documentation, plus the
three small upstream fixes.

Pull request: https://github.com/banbar/GMT458-Final-Project-DiDE/pull/3

![Pull request](images/ss/14-pull-request.png)

## References

Fielding, R. T., & Taylor, R. N. (2002). Principled design of the modern Web architecture.
*ACM Transactions on Internet Technology, 2*(2), 115–150. https://doi.org/10.1145/514183.514185

Goodchild, M. F. (2007). Citizens as sensors: The world of volunteered geography.
*GeoJournal, 69*(4), 211–221. https://doi.org/10.1007/s10708-007-9111-y

Guttman, A. (1984). R-trees: A dynamic index structure for spatial searching. In *Proceedings of
the 1984 ACM SIGMOD International Conference on Management of Data* (pp. 47–57).
https://doi.org/10.1145/602259.602266

Wang, J. (1999). A survey of web caching schemes for the Internet. *ACM SIGCOMM Computer
Communication Review, 29*(5), 36–46. https://doi.org/10.1145/505696.505701

---

DiDE is licensed under the GNU GPL v3.0; this fork keeps that license.
