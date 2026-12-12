# Earthquake Monitoring Platform

A real-time **earthquake data monitoring** backend that ingests, normalizes,
deduplicates and serves publicly published seismic event records from
**AFAD** (Turkey) and **USGS** (United States).

> ⚠️ **This is a monitoring/aggregation platform, not a prediction system.**
> It does **not** predict earthquakes and is **not** a certified
> early-warning system. It republishes third-party seismic network data for
> situational awareness, dashboards and research. Do not use it as the sole
> basis for life-safety decisions — always refer to your national disaster
> management authority (e.g. AFAD in Turkey) for official warnings.

---

## 1. Architecture

```
                       ┌──────────────────────┐
                       │   AFAD event-service  │
                       │  (poll every 15s)      │
                       └──────────┬────────────┘
                                  │ httpx (retry + backoff)
                       ┌──────────▼────────────┐        ┌───────────────────┐
                       │   Ingestion Worker     │◄──────►│  provider_status   │
                       │ (independent process)  │        │   (health table)   │
                       └──────────┬────────────┘        └───────────────────┘
                                  │ upsert (ON CONFLICT DO NOTHING)
                       ┌──────────▼────────────┐
                       │  PostgreSQL + PostGIS  │
                       │   earthquakes table    │
                       └──────────┬────────────┘
                                  │
                       ┌──────────▼────────────┐
                       │     FastAPI (API)      │◄── Nginx (TLS termination,
                       └────────────────────────┘     rate limiting)
                                  ▲
                       ┌──────────┴────────────┐
                       │  USGS FDSNWS endpoint  │
                       │  (poll every 60s)      │
                       └────────────────────────┘
```

* **Ingestion is independent of the API.** The `worker` container polls AFAD
  and USGS on their own asyncio tasks/intervals and writes directly to
  Postgres. The `api` container only reads/serves. Either can restart or
  scale without affecting the other.
* **Deduplication** is enforced at the database layer with a
  `UNIQUE (source, source_event_id)` constraint, written via
  `INSERT ... ON CONFLICT DO NOTHING` — safe under concurrent pollers and
  immune to "check-then-insert" races.
* **Provider health** (`provider_status` table) is updated after every poll
  cycle (success or failure) so `/api/v1/sources/status` never needs to call
  upstream providers synchronously.
* **All timestamps are stored and returned in UTC** (`DateTime(timezone=True)`
  columns; naive provider timestamps are assumed UTC and made explicit on
  ingest).

### Project layout

```
app/
  main.py                 FastAPI app factory, middleware, error handlers
  config.py               Settings (env-driven, no hardcoded secrets)
  database.py             Async SQLAlchemy engine/session
  models/                 ORM models (Earthquake, ProviderStatus)
  schemas/                Pydantic request/response schemas
  providers/              AFAD + USGS HTTP clients & normalization
  services/                normalization + geo helper functions
  workers/ingestion.py    Independent background ingestion worker
  api/v1/endpoints/       REST endpoints
  core/                   logging, retry/backoff
alembic/                  DB migrations (hand-reviewed, tested up/down)
docker/                   Dockerfile entrypoints + nginx config
tests/                    pytest suite (unit + integration)
docker-compose.yml        db + api + worker + nginx
docker-compose.test.yml   disposable Postgres+PostGIS for integration tests
```

---

## 2. Data sources — honesty notes

* **USGS**: uses the official, documented **FDSNWS Event Web Service**
  (`https://earthquake.usgs.gov/fdsnws/event/1/query`, GeoJSON format).
  See https://earthquake.usgs.gov/data/comcat/ and
  https://earthquake.usgs.gov/earthquakes/feed/v1.0/geojson.php for the
  format spec. This is stable and well-documented.
* **AFAD**: AFAD (`deprem.afad.gov.tr`) does **not** publish a formally
  versioned public API specification. `app/providers/afad.py` targets the
  real, publicly reachable service path `/apiv2/event/filter` under that
  host, which is the endpoint commonly used by third-party tooling. Because
  AFAD can change its response shape without notice, the parser is
  deliberately defensive: it tries several plausible field names for every
  attribute (id, lat/lon, magnitude, depth, time, place) and skips
  individual malformed records rather than failing an entire poll cycle.
  **Before relying on this in production, `curl` the configured
  `AFAD_BASE_URL`+`AFAD_EVENT_PATH` and confirm the current field names
  still match `app/providers/afad.py`'s `_ID_KEYS` / `_LAT_KEYS` / etc.
  lists** — adjust them there if AFAD has changed its format.

---

## 3. Requirements

* Docker Engine 24+ and the Docker Compose plugin (`docker compose`), **or**
* Python 3.12+ and a local PostgreSQL 14+ with the PostGIS extension, for
  running outside containers.

---

## 4. Quick start (Docker Compose — recommended)

```bash
git clone <this-repo> earthquake-monitor
cd earthquake-monitor
cp .env.example .env
# edit .env: set a real POSTGRES_PASSWORD at minimum

docker compose up -d --build
```

This starts:
* `db` — `postgis/postgis:16-3.4`, persistent volume `pgdata`
* `api` — FastAPI app on `:8000`, runs `alembic upgrade head` on boot
* `worker` — the dedicated ingestion worker (AFAD every 15s, USGS every 60s)
* `nginx` — reverse proxy on `:80` (and `:443` once certs are configured)

Check it's alive:

```bash
curl http://localhost/health
curl http://localhost/api/v1/earthquakes/latest?limit=5
```

Interactive API docs: `http://localhost:8000/docs` (direct) or through nginx
at `http://localhost/docs`.

Stop everything: `docker compose down` (add `-v` to also drop the DB volume).

---

## 5. Linux installation (without Docker)

```bash
# 1. System packages (Debian/Ubuntu example)
sudo apt-get update
sudo apt-get install -y python3.12 python3.12-venv postgresql postgresql-contrib postgresql-16-postgis-3 nginx

# 2. Database
sudo -u postgres psql -c "CREATE USER earthquake WITH PASSWORD 'changeme';"
sudo -u postgres psql -c "CREATE DATABASE earthquake_monitor OWNER earthquake;"
sudo -u postgres psql -d earthquake_monitor -c "CREATE EXTENSION IF NOT EXISTS postgis;"

# 3. App
git clone <this-repo> earthquake-monitor
cd earthquake-monitor
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # edit DB credentials to match step 2

# 4. Migrate
alembic upgrade head

# 5a. Run API (single process, dev mode — set INGESTION_WORKER_ENABLED=true in .env)
uvicorn app.main:app --host 0.0.0.0 --port 8000

# 5b. OR run API and worker as separate processes (recommended, matches prod)
# terminal 1:
INGESTION_WORKER_ENABLED=false uvicorn app.main:app --host 0.0.0.0 --port 8000
# terminal 2:
python -m app.workers.ingestion

# 6. (Optional) put nginx in front — see docker/nginx/nginx.conf for a
#    template; install it at /etc/nginx/sites-available/earthquake-monitor
#    and adjust `proxy_pass` to http://127.0.0.1:8000.
```

Run as a systemd service in production (example unit files aren't included
by default — use `docker compose` for the maintained, tested path, or adapt
`docker/entrypoint-api.sh` / `docker/entrypoint-worker.sh` into
`ExecStart=` lines).

---

## 6. HTTPS setup

Nginx terminates TLS in front of the API. Two options:

**Self-signed (dev/testing):**
```bash
mkdir -p docker/nginx/certs
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout docker/nginx/certs/privkey.pem \
  -out docker/nginx/certs/fullchain.pem \
  -subj "/CN=localhost"
```
Then uncomment the `server { listen 443 ssl; ... }` block in
`docker/nginx/nginx.conf` and `docker compose restart nginx`.

**Let's Encrypt (production):** point `certbot` (standalone or the nginx
plugin) at your domain, drop the resulting `fullchain.pem`/`privkey.pem`
into `docker/nginx/certs/`, uncomment the same block, and set up a renewal
cron job (`certbot renew`).

---

## 7. Configuration

All configuration is via environment variables — see `.env.example` for the
full, documented list. Highlights:

| Variable | Default | Purpose |
|---|---|---|
| `AFAD_POLL_INTERVAL_SECONDS` | `15` | AFAD polling frequency |
| `USGS_POLL_INTERVAL_SECONDS` | `60` | USGS polling frequency |
| `AFAD_LOOKBACK_MINUTES` / `USGS_LOOKBACK_MINUTES` | `60` | Window re-fetched each poll (overlap is fine — dedup handles it) |
| `HTTP_MAX_RETRIES` / `HTTP_BACKOFF_BASE_SECONDS` / `HTTP_BACKOFF_MAX_SECONDS` | `5` / `1` / `60` | Exponential backoff for upstream HTTP calls |
| `INGESTION_WORKER_ENABLED` | `true` | Whether this process also runs the ingestion worker (set `false` for the `api` container; `true` for `worker`) |
| `CORS_ORIGINS` | `*` | Comma-separated allowed origins |
| `TRUSTED_HOSTS` | `*` | Comma-separated allowed `Host` headers |

No secrets are hardcoded anywhere in the codebase; `.env` is git-ignored.

---

## 8. API reference

Base path: `/api/v1`. All list endpoints return JSON; `/earthquakes/geojson`
returns a standard GeoJSON `FeatureCollection`.

| Method | Path | Description |
|---|---|---|
| GET | `/health` | Liveness/readiness (checks DB connectivity) |
| GET | `/api/v1/earthquakes` | Paginated, filterable list (`min_magnitude`, `max_magnitude`, `source`, `start_time`, `end_time`, `min_depth`, `max_depth`, `sort_by`, `sort_dir`, `page`, `page_size`) |
| GET | `/api/v1/earthquakes/latest` | Most recent N events (`limit`, `source`, `min_magnitude`) |
| GET | `/api/v1/earthquakes/nearby` | Events within `radius_km` of `(latitude, longitude)`, PostGIS-powered, nearest-first |
| GET | `/api/v1/earthquakes/geojson` | Same filters as the list endpoint, GeoJSON output |
| GET | `/api/v1/earthquakes/{id}` | Single record by UUID (404 if missing) |
| GET | `/api/v1/statistics` | Aggregates over a `hours` look-back window: counts, avg/min/max magnitude, magnitude-bucket histogram, per-source breakdown |
| GET | `/api/v1/sources/status` | Per-provider health: last success/failure, consecutive failures, records ingested |

All query parameters are validated by Pydantic/FastAPI (type, range, and
enum/regex constraints) before touching the database; filters are built with
SQLAlchemy's parameterized expression API, so there is no raw string
interpolation into SQL anywhere in the codebase (see
`test_sql_injection_attempt_in_sort_by_rejected`).

Full interactive schema: `/docs` (Swagger UI) or `/redoc`.

---

## 9. Testing

```bash
pip install -r requirements-dev.txt

# Unit tests only (normalization, provider parsing via respx-mocked HTTP,
# retry/backoff) -- no external services, no database required:
pytest tests/test_normalization.py tests/test_providers_afad.py \
       tests/test_providers_usgs.py tests/test_retry.py -v

# Full suite, including DB-backed integration tests (API endpoints, dedup,
# provider-health bookkeeping) -- needs a disposable Postgres+PostGIS:
docker compose -f docker-compose.test.yml up -d
TEST_POSTGRES_PORT=55432 pytest -v
docker compose -f docker-compose.test.yml down -v
```

DB-dependent tests are tagged `@pytest.mark.requires_db` and **automatically
skip** (not fail) if no reachable test database is configured, so `pytest`
alone is always safe to run.

**What was actually executed while building this** (for transparency): the
full 57-test suite was run in the development sandbox against a real local
PostgreSQL 16 + PostGIS 3.4 instance — all 57 passed, 0 failed, 0 skipped.
The `alembic upgrade head` / `alembic downgrade base` cycle was also run
against a fresh database and completed without error, and the API was
booted with `uvicorn` and exercised live via `curl` against every endpoint
(`/health`, `/api/v1/earthquakes`, `/latest`, `/nearby`, `/geojson`,
`/statistics`, `/sources/status`, and the `/docs` and `/openapi.json`
routes) to confirm end-to-end behavior, not just unit-level correctness.
No live calls were made to the real AFAD or USGS services during
development or testing — all provider HTTP interaction in tests is mocked
with `respx`.

Test coverage includes:
* Normalization: timestamp parsing (ISO+Z, ISO+offset, naive-as-UTC, epoch
  millis), defensive field-name fallback, numeric coercion, zero-vs-missing
  handling.
* AFAD/USGS providers: happy path, alternate field names, malformed-record
  skipping, unrecognized payload shape, HTTP 5xx → `ProviderFetchError`,
  persistent timeout → retry exhaustion.
* Retry/backoff: success without retry, recovery after transient failure,
  exhaustion after N attempts, exception-type filtering.
* Database: insert, duplicate-prevention (same source+id is a no-op), same
  external id from two different sources is NOT treated as a duplicate,
  empty-batch no-op.
* Ingestion worker: provider marked unhealthy after 3 consecutive failures,
  recovers to healthy on next success, fetched/inserted counters update.
* API: every endpoint, pagination math, every filter, 404 on missing id,
  422 on invalid UUID / invalid magnitude / a SQL-injection-shaped `sort_by`
  value, GeoJSON shape, nearby ordering, statistics aggregation.

---

## 10. Database migrations

```bash
# Apply all migrations
alembic upgrade head

# Create a new migration after changing app/models/*
alembic revision --autogenerate -m "describe the change"
# review the generated file before committing -- autogenerate is a
# starting point, not a guarantee, especially for PostGIS-typed columns.

# Roll back one step
alembic downgrade -1
```

---

## 11. Reliability & security summary

* **Retries**: all upstream HTTP calls use exponential backoff with jitter
  (`app/core/retry.py`), capped by `HTTP_MAX_RETRIES` / `HTTP_BACKOFF_MAX_SECONDS`.
* **Timeouts**: every provider request has an explicit timeout
  (`AFAD_REQUEST_TIMEOUT_SECONDS` / `USGS_REQUEST_TIMEOUT_SECONDS`).
* **Partial-failure isolation**: a malformed individual record never aborts
  a whole poll cycle; a failing provider never blocks the other.
* **SQL injection**: all queries go through SQLAlchemy's Core/ORM expression
  API with bound parameters; the only "stringly-typed" input (`sort_by`) is
  constrained by a FastAPI `pattern` regex to a fixed enum of real column
  names before it's ever used to look up an attribute.
* **Secrets**: only ever read from environment variables / `.env`; nothing
  is hardcoded in source control; `.env` is git-ignored.
* **Timestamps**: always stored and emitted as UTC (`DateTime(timezone=True)`).
* **Source attribution**: the original raw provider payload is preserved
  verbatim in `earthquakes.raw_data` (JSONB) alongside the normalized
  fields, for auditability.

---

## 12. Known limitations / honest caveats

* AFAD's response schema is not formally documented; the parser is
  defensive but should be spot-checked against the live service periodically.
* This system is read-heavy and does not implement write/auth-protected
  endpoints (there are none needed for the required scope); `API_KEY` is
  reserved in config for future protected endpoints but is not currently
  enforced anywhere.
* GeoJSON/nearby queries assume WGS84 (SRID 4326) throughout, matching both
  providers' native coordinate systems.
