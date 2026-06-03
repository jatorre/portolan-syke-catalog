# 🇫🇮 Finnish Environment Institute (SYKE) — Portolan catalog

A Portolan spatial-data catalog from **Finnish Environment Institute (SYKE)**: git-sourced metadata, published to object storage as a **static Apache Iceberg REST catalog** + STAC + OGC API - Records + direct download — readable with no server.

**Catalog endpoint (Iceberg REST):** `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-syke-catalog`

## Datasets

| Dataset | What it is | Access |
|---|---|---|
| **Natura 2000 sites** (`natura2000`) | EU Natura 2000 protected network (SAC + SPA), via SYKE. | `v2.natura2000` · `v3.natura2000` |
| **Classified groundwater areas** (`pohjavesialue`) | SYKE classified groundwater areas (VHS2022). | `v2.groundwater` · `v3.groundwater` |
| **Flood-hazard zones** (`tulvavaarakartta`) | SYKE flood inundation zones by return period. | `v2.flood_hazard` · `v3.flood_hazard` |

## Read it — no credentials, no server

**ATTACH (DuckDB / Snowflake):**
```sql
INSTALL iceberg; LOAD iceberg; INSTALL httpfs; LOAD httpfs;
ATTACH 'cat' (TYPE iceberg, ENDPOINT 'https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-syke-catalog', AUTHORIZATION_TYPE 'none');
SELECT * FROM cat.v2.natura2000 LIMIT 10;
```

**Discover:** [`catalog.json`](catalog.json) (STAC) · [`records/catalog.json`](records/catalog.json) (OGC API - Records) · [`index.html`](https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/repo/portolan-syke-catalog/index.html) (human view). Direct GeoParquet download links are in the explorer.

## Contributing
Fix or extend the catalog with a **pull request** (edit `portolan.config.json` / `datasets/<id>.json` / the Iceberg metadata, then run `tools/generate_stac.py` + `tools/validate.py`); a merge republishes to the bucket. Data bytes live on the bucket, never in git. See [`AGENTS.md`](AGENTS.md) for the agent-facing guide and the opt-in usage-report channel.

## License
Data: **CC-BY-4.0** (© Finnish Environment Institute (SYKE)). Tooling: Apache-2.0. See [`LICENSE`](LICENSE).

## Part of a federation
One child of the Portolan Helsinki *catalog of catalogs*: `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/catalog/stac.json`

