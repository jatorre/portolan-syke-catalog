# 🇫🇮 Finnish Environment Institute (SYKE) — Portolan catalog

A git-backed Portolan spatial-data catalog from **Finnish Environment Institute (SYKE)**: git-sourced STAC metadata, published to object storage as a **static Apache Iceberg REST catalog** + STAC + direct GeoParquet download — readable with no server.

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
SELECT * FROM cat.v3.natura2000 LIMIT 10;
```

**Discover:** [`catalog.json`](catalog.json) (root STAC Catalog) → each [`<id>/collection.json`](tulvavaarakartta/collection.json) (STAC Collection, carrying the Iceberg + git extensions). Each collection ships a direct GeoParquet asset and an `iceberg` asset for the live `v3.<table>` table.

## Contributing
Fix or extend the catalog with a **pull request** editing `catalog.json` or `<id>/collection.json` (see each collection's `git:edit_url`). Data bytes live on the bucket, never in git. See [`AGENTS.md`](AGENTS.md) for the agent-facing guide.

## License
Data: **CC-BY-4.0** (© Finnish Environment Institute (SYKE)). Tooling: Apache-2.0. See [`LICENSE`](LICENSE).

## Part of a federation
One child of the Portolan Helsinki *catalog of catalogs*: `https://8et4c.upcloudobjects.com/carto-ogc-connect-helsinki/catalog/stac.json`

