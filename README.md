<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query Azure Cost Management Spend by Scope, Date and Dimension in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-azure-cost/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-azure-cost/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-azure-cost/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-azure-cost?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/azure-cost/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-azure-cost</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A Azure Cost Management actual and amortized cost as typed DuckDB rows. The `cost_query` table function pulls a subscription's, resource group's, billing account's or management group's spend by day or month over a trailing restatement window, optionally grouped by dimension (ResourceGroup, ServiceName, Meter, ...) or tag key, as (date, grouping dims, cost, currency) rows plus a marker row carrying the next watermark. Azure restates past days' costs, so apply results by overwriting the window `[_restated_from, _watermark_next]` keyed on (scope, date, grouping dims), never by a blind `INSERT`. A credential-free `dimensions` view lists the `group_by` tokens `cost_query` accepts.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/azure-cost/">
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

ATTACH 'azure' AS azure (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-azure-cost'
);

-- Bind cost_query and expose its result columns (credential-free; drop
-- LIMIT 0 and attach an azure_graph secret to pull real daily cost)
SELECT date, cost, currency
FROM azure.main.cost_query(
  'subscriptions/00000000-0000-0000-0000-000000000000',
  '2026-01-01',
  '2026-01-31'
)
LIMIT 0;

-- Bind cost_query grouped by resource group and expose its result columns,
-- including the ResourceGroup dimension column (credential-free)
SELECT date, "ResourceGroup", cost, currency
FROM azure.main.cost_query(
  'subscriptions/00000000-0000-0000-0000-000000000000',
  '2026-01-01',
  '2026-01-31',
  group_by := 'Dimension:ResourceGroup'
)
LIMIT 0;

-- Browse the credential-free dimensions manifest to discover the group_by
-- tokens cost_query accepts (runs with no secret)
SELECT token, kind FROM azure.main.dimensions ORDER BY kind, token;
```

## Documentation

- **[Orchard: Query Azure Cost Management Spend by Scope, Date and Dimension](https://query.farm/products/orchard/connectors/azure-cost/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/azure-cost/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
