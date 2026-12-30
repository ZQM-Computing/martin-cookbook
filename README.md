# Martin Cookbook — serve PostGIS vector tiles to web maps

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)


## Purpose and scope

A **Martin cookbook** for serving vector tiles straight from PostGIS, with function sources and tile serving at scale. Patterns are drawn from the ZQM fleet's running Martin installs (1.15.0 on Node-1, 1.16.1 on Node-3, both verified `/catalog` and tile endpoints against Natural Earth tables in PostGIS) (as of Oct 2026; verify against the current fleet). It is intended for GIS engineers and web-mapping developers who want live vector tiles without a tile cache; validate each pattern against your own data, software versions, and operating environment before adopting it.

Geospatial developers building web maps with MapLibre or similar clients, who want tiles generated live from their database rather than pre-rendered.

## Status

**Status:** Active, public — first executable table-source pattern added. CI is configured to seed disposable PostGIS, launch pinned Martin 1.16.1, and smoke-test the catalog, TileJSON, and tile endpoint. A configured workflow is not evidence of a successful run; check the linked commit's Actions result for current execution status.

**What this repository is:** Martin patterns — Postgres table sources, function sources, tile endpoints, and service deployment.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Martin 1.15.0 or 1.16.1 (note version-specific behavior: 1.15.0 rejects `--postgres`; 1.16.1 ignores the `srv` config key and takes CLI flags)
- Postgres with PostGIS and a table to serve (see [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook))
- Bash

## Quickstart

Pattern 01 is the implemented table-source example. Reproduce the bounded smoke test with a **disposable PostGIS database** and Docker available locally. The test seeds one synthetic point, starts the pinned Martin 1.16.1 container, and checks the catalog, TileJSON, and tile response:

```bash
python -m pip install 'psycopg[binary]==3.2.9'
export DATABASE_URL='postgresql://postgres:local-only-password@127.0.0.1:15432/martin_test'
python tests/seed_database.py
bash tests/smoke-test.sh
```

The test expects the disposable database to be reachable at the supplied URL and Martin's test listener on `127.0.0.1:13000`; confirm the port is free. The smoke script removes the Martin container and temporary files on exit. Remove the disposable database separately after confirming its identity. Do not substitute a production database or expose the test listener to an untrusted network. Patterns 02–05 remain design-only.

## Examples / Patterns

### Patterns

| # | Example | Status | What it demonstrates |
|---|---------|--------------------------|
| 01 | [01-table-source](examples/01-table-source/README.md) | Implemented; disposable PostGIS/Martin smoke test configured in CI | Explicit PostGIS table source; `/catalog`, TileJSON, and tile smoke test |
| 02 | [02-function-source](examples/02-function-source/README.md) | Written — design-only, gate 1 target | Function sources for parameterized tiles (bbox, filters, simplification) |
| 03 | [03-maplibre-client](examples/03-maplibre-client/README.md) | Written — design-only, gate 1 target | Consuming Martin tiles in a MapLibre GL JS map (see maplibre-cookbook) |
| 04 | [04-service-deploy](examples/04-service-deploy/README.md) | Written — design-only, gate 1 target | Running Martin as a service with connection settings and health checks |
| 05 | [05-full-workflow](examples/05-full-workflow/README.md) | Written — design-only, gate 1 target | End-to-end: PostGIS table → Martin tiles → web map |

### Repository layout

```text
martin-cookbook/
├── examples/01-table-source/  # explicit PostGIS table source
├── tests/                    # contract and live smoke tests
├── .github/workflows/        # disposable PostGIS integration CI
├── README.md
└── LICENSE
```

## Validation

### Validation

The configured workflow creates a disposable PostGIS 16 / PostGIS 3.5 service, seeds one synthetic point, validates shell syntax, starts the pinned Martin 1.16.1 container, and checks `/catalog`, TileJSON for `/places`, and a non-empty vector tile. A passing run demonstrates this fixture and configuration only. It does not prove production throughput, authorization, cache policy, deployment hardening, multi-table behavior, or compatibility with every Martin release. Check the current commit's Actions result for execution evidence.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The implemented table-source configuration explicitly declares `srid: 4326`; the disposable fixture stores a PostGIS Point in SRID 4326 with longitude/latitude coordinate values. Confirm that the configured SRID matches the actual table geometry before serving it. Vector tile coordinates and client map projections are not interchangeable with source-table coordinates; do not use tile coordinates or display distances for survey or engineering measurements. Reproject explicitly for analytical operations requiring projected units.

## Data provenance and licensing

### Data provenance and licensing

The live smoke test inserts one synthetic point labelled `Synthetic test point` into a disposable database. It is a transport/endpoint fixture, not real geographic evidence. Local deployments may serve operator-selected tables; document source, license, sensitivity, CRS, and update lineage for those data. Repository code is MIT-licensed; Martin, PostGIS, PostgreSQL, client software, and datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

The workflow requests one catalog, one TileJSON document, and one tile for one synthetic feature. It does not benchmark concurrency, large geometries, high-cardinality attributes, cache hit rates, query plans, database load, or network throughput. Production sizing and tile performance must be measured with representative data and workload. Patterns 02–05 remain design-only.

## Security

### Security

Use a dedicated read-only database role restricted to the intended schema/table and attributes. Keep `DATABASE_URL` outside committed configuration and logs. The test starts Martin on a listener bound to `0.0.0.0:13000` within its host-network container; this is a local smoke-test arrangement, not a safe public deployment default. Restrict network access to the listener and database, review tile-visible columns, and add authentication/authorization at an appropriate service boundary before exposing sensitive data. Do not use a database superuser for a deployed service.

## Relationships

### Relationships

- **Runtime data dependency:** Martin reads an operator-managed PostGIS table; [PostGIS cookbook](https://github.com/ZQM-Computing/postgis-cookbook) documents the database patterns.
- **Client integration:** [MapLibre cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) documents browser-side rendering; the cookbook does not provision a client application.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series and is not a runtime dependency.

### More from this series

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [maplibre-cookbook](https://github.com/ZQM-Computing/maplibre-cookbook) — MapLibre GL JS custom layers, 3D terrain, performance tuning, interactive maps
- [geoserver-cookbook](https://github.com/ZQM-Computing/geoserver-cookbook) — Publishing, styling, federation, and securing OGC services with GeoServer and PostGIS

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The implemented smoke test pins Martin 1.16.1, PostGIS 16 / PostGIS 3.5, and psycopg 3.2.9; fleet observations also mention Martin 1.15.0, whose CLI behavior differs. Validate configuration flags and source behavior against the exact runtime version before upgrades. CI evidence is commit-specific.

### Roadmap

- First pattern pass: table source (01), then function source (02)
- Second pass: client + deployment (03, 04)
- Version-notes page covering the 1.15.0 / 1.16.1 CLI and config differences found on the fleet

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

### License

MIT — see [LICENSE](LICENSE). Third-party software and datasets retain their own terms.
