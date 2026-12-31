# dbt retail analytics

A small practice project. It sets up dbt on one table of retail orders: a source, a staging model and two tests. It does not answer a business question.

For complete dbt projects with a star schema, tests and CI, see [clv-driven-inventory](https://github.com/VuHongVi/clv-driven-inventory) and [marketing-budget-allocation](https://github.com/VuHongVi/marketing-budget-allocation).

## What is in it

| Layer | Object | Grain | What it does |
|---|---|---|---|
| Source | `retail.orders`, in `DBT_LEARN_DB.RAW` | expected: one row per order | The raw orders |
| Staging | `stg_orders`, a view | one row per order | Keeps `order_id`, `order_date`, `status` and `amount`. Trims `status` and makes it lower case, so spaces and capitals do not split one status into several. |

There are no marts, seeds, snapshots, macros or analyses.

## What is tested

`order_id` in `stg_orders` is unique and never empty, so the model does hold one row per order. Nothing checks the values of `status`, the range of `amount` or how fresh the table is.

## How to run

The raw table is not in this repository. You need a warehouse with a table `orders` in the database `DBT_LEARN_DB`, schema `RAW`, and a dbt profile named `default` that points to it.

```bash
dbt debug
dbt build
```

## Limits

- One model on one table. This is practice, not analysis.
- The data is not included and there is no CI, so the result cannot be checked from here.
- The columns have no descriptions, and the currency of `amount` is not documented.

## Licence

No data is included.
