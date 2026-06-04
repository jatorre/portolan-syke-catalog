# AGENTS.md — guide for AI agents

This repository **is a git-backed Portolan spatial-data catalog**: one publisher
(**Finnish Environment Institute (SYKE)**), defined as git-tracked STAC metadata, served as
static files on object storage. No server, no API keys. Read `catalog.json` for this catalog's
endpoint, datasets, and source repository.

**Catalog endpoint (Iceberg REST):**
`https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-syke-catalog`

## Layout (what git tracks — Portolan model 3)

- `catalog.json` — root STAC Catalog. Carries the git-backed-catalog extension
  (`git:repository`, `git:ref`, `git:provider`) and `child` links to each collection.
- `versions.json` — catalog-level version manifest.
- `<id>/collection.json` — one STAC Collection per dataset, carrying the
  stac-iceberg-extension (`iceberg:catalog_uri`, `iceberg:table_id`, `iceberg:current_snapshot_id`)
  and assets pointing at the bucket.
- `<id>/versions.json` — per-collection version manifest.
- `.portolan/` — Portolan CLI state.

**The data bytes live on the bucket, never in git** (`*.parquet` is gitignored). Each
collection ships both a direct GeoParquet asset and an `iceberg` asset (the live
`v3.<table>` Apache Iceberg table under `data/v3/`).

## How to READ the data (no credentials)

All paths below resolve under the catalog endpoint (= `iceberg:catalog_uri`):

- **ATTACH (DuckDB / Snowflake):** `ATTACH 'cat' (TYPE iceberg, ENDPOINT '<endpoint>', AUTHORIZATION_TYPE 'none');`
  then `SELECT * FROM cat.v3.<table>;`
- **Scan a table directly (DuckDB):** `iceberg_scan('<endpoint>/data/v3/<table>/metadata/v1.metadata.json')`
- **Direct download:** the per-collection GeoParquet asset, `<endpoint>/<id>/<id>.parquet`.
- **Discover:** STAC `catalog.json` → each `<id>/collection.json`.

Geometry is WKB (`geom_wkb`) in `v2.*` tables, native `GEOMETRY` (`geom`, OGC:CRS84) in `v3.*`.
Before composing a query, read each collection's metadata (title / description / license) and
its columns.

## How to CONTRIBUTE

- **Fix / extend metadata** → PR editing `catalog.json` or `<id>/collection.json` (see each
  collection's `git:edit_url`).
- **Add / update data bytes** → upload the GeoParquet + Iceberg metadata to the bucket, then PR
  the matching `collection.json`. A PR cannot carry the bytes — that is deliberate.
- **Report a problem** → open an issue (`issues` link in `catalog.json`).

## Conventions — what NOT to do

- Git holds the **definition**; the bucket holds **data**. Never commit parquet.
- Never delete the bucket's `v1/` (Iceberg REST) or `data/` (Iceberg tables) — that is the live
  `ATTACH` layer.
- Query is the engine's native SQL. There is no custom query API.
- This is an **open, public, anonymous** catalog. Authentication/private data is out of scope.
