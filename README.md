<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Netlify Sites, Deploys, Builds, DNS and Team Data in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-netlify/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-netlify/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-netlify/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-netlify?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/netlify/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-netlify</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Netlify as SQL, read-only, through the [Netlify API v1](https://open-api.netlify.com/):
every site and how it builds, every deploy and why it failed, builds and build minutes,
domains, Netlify DNS and TLS certificates, environment variable **names**, notification
and build hooks, forms, functions, split tests, team members and the audit log.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/netlify/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'netlify' AS netlify (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-netlify'
);

-- The deployments columns (binds only; create a netlify secret and drop
-- LIMIT 0 for rows)
SELECT project, environment, state, branch, created_at
FROM netlify.main.deployments
LIMIT 0;

-- The unified.runs columns (binds only; create a netlify secret and drop
-- LIMIT 0 for rows)
SELECT orchestrator, run_id, pipeline, status, queued_at
FROM netlify.unified.runs
LIMIT 0;

-- Plan and site quota usage per account
SELECT slug, type_name, sites_used, sites_included
FROM netlify.main.accounts
ORDER BY slug;
```

## Documentation

- **[Orchard: Query Netlify Sites, Deploys, Builds, DNS and Team Data](https://query.farm/products/orchard/connectors/netlify/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/netlify/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # bun unit tests (state mapping, pushdown, paging, masking, backoff)
make test-sql                  # test/sql/netlify.test through Haybarn 2.0 (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
