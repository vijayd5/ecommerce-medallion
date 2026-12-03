# Ecommerce Medallion Project

Databricks medallion architecture (bronze → silver → gold) in Unity Catalog catalog `ecommerce`.

## Layout
- `notebooks/` — ETL notebooks (setup, dim bronze/silver/gold, orders 3-tier, views)
- `queries/` — saved SQL queries
- `seed_data/` — source CSVs (dimension tables + 365 daily order files)
- `docs/` — project inventory

## Schemas
- `ecommerce.bronze` — raw ingests (`brz_*`)
- `ecommerce.silver` — cleaned dims/fact (`slv_*`)
- `ecommerce.gold` — masters, fact, views (`gold_*`, `order_items_detail_vw`)

## Run order
NB00_setup → NB01_dim_bronze → NB01_dim_silver → NB01_dim_gold → NB01_orders_3_tiers → NB01 Ecom_Views
