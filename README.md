# opencart-filter-system

SQL scripts for building a complete product filter system in OpenCart 3.x.

## What's inside

A set of `INSERT IGNORE` migrations that populate the standard OpenCart filter tables:

| Table | Purpose |
|---|---|
| `oc_filter_group` | Filter group IDs and sort order |
| `oc_filter_group_description` | Group names (multilingual-ready) |
| `oc_filter` | Individual filter values per group |
| `oc_filter_description` | Value labels |
| `oc_product_filter` | Product ↔ filter bindings |
| `oc_category_filter` | Category ↔ filter group bindings |

Scripts use `INSERT IGNORE` — safe to re-run without duplicates.

## Included filter sets

- **Waterproofing (Гидроизоляция)** — 7 filter groups: type, material, application, manufacturer, roll width/length, density
- **Lumber (Пиломатериалы)** — 8 filter groups: material type, wood species, cross-section, length, grade, treatment, moisture, application

## How to use

1. Back up your database
2. Open the SQL file in any MySQL client (phpMyAdmin, DBeaver, CLI)
3. Replace the table prefix if yours differs from `oc_`
4. Run the script — all inserts are idempotent (`INSERT IGNORE`)
5. In OpenCart admin → Catalog → Filters: verify the groups appeared
6. Assign filters to categories via Catalog → Categories → [edit] → Filters tab

## Requirements

- OpenCart 3.x (table structure compatible with 3.0.x–3.0.3.x)
- MySQL / MariaDB
- Table prefix: `oc_` (adjust if different)

## Structure

```
opencart-filter-system/
├── filter_waterproofing_lumber.sql   # filter groups 27–41, values 344+
└── README.md
```

## Related

- [opencart-seo-migrations](https://github.com/Svyatec/opencart-seo-migrations) — bulk SEO meta tags via SQL

---

Part of the tooling built for [bir-stroy.ru](https://bir-stroy.ru) — a building materials OpenCart store.
