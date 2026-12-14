# PostgreSQL 17 + PostGIS 3, built for the host architecture (amd64 and arm64).
# The official postgis/postgis image ships amd64 only, which runs slowly under
# emulation on ARM computers and would distort load-test results there.
FROM postgres:17-bookworm
RUN apt-get update \
 && apt-get install -y --no-install-recommends postgresql-17-postgis-3 \
 && rm -rf /var/lib/apt/lists/*
