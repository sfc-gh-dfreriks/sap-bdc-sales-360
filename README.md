# SAP BDC Sales 360

A reference implementation showing how to turn **SAP Business Data Cloud (BDC)
Standard Data Products** into a live, AI-powered **sales & CRM analytics** app on
Snowflake — using a **medallion architecture**, a governed **semantic view**, a
**Cortex Agent**, and a self-contained **Snowflake Native App** (React + Express
on Snowpark Container Services), deployable across multiple regions.

Zero ETL. Zero copy. Full SAP business context preserved.

## What's in here
```
sap-bdc-sales-360/
├── sql/     01_l0_sources.md · 02_l1_curated_tables · 03_l2_analytics_dynamic_tables · 04_semantic_view · 05_cortex_agent
├── app/     Native App package (manifest, setup.sql, service_spec, snowflake.yml)
├── service/app/  React (Vite) client + Express server + Dockerfile
├── scripts/ build_and_push · migrate_data · deploy_native_app · create_org_listing
├── presales_kit/Presales kit: decks, Word guides, walkthrough video (see Presales kit)
└── docs/    ARCHITECTURE.md · INSTALL.md · DEMO_GUIDE.md · demo deck (.pptx)
```

## Architecture at a glance
`SAP BDC Sales/CRM/Product (L0)` → `SAP_BDC_L1 curated tables (L1)` →
`SALES_360_L2 dynamic tables + ML (L2)` → `SAP_SALES_360_ANALYTICS semantic view` →
`SAP_SALES_360_AGENT` + Native App Chat. Detail: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Quick start
- **Data platform + agent:** run `sql/02`→`sql/05`, then chat with `SAP_SALES_360_AGENT` in Snowflake CoWork.
- **Native App:** `build_and_push.sh` → `migrate_data.py` → `deploy_native_app.py` → `create_org_listing.py`. Runbook: [`docs/INSTALL.md`](docs/INSTALL.md).

## The app
A React dashboard: **Ask Cortex, Executive Dashboard, Funnel, Customer Health, Products, Leaderboard,
Forecast, BDC Sources & Lineage**. It opens on the Executive Dashboard. There is no in-app
chat page; ask `SAP_SALES_360_AGENT` in Snowflake CoWork for free-form questions.

**Ask Cortex** is the first sidebar item, and every data page has an "Ask Cortex about <page>" button with two suggested questions. The server gathers live facts for that page from the app's own tables and asks Snowflake Cortex (`SNOWFLAKE.CORTEX.COMPLETE`, default model `claude-sonnet-4-5`, override with `CORTEX_MODEL`) for a markdown analysis; the call runs as a background job polled every 2 s (`POST`/`GET /api/ask-cortex`). In the Native App it reads the bundled `APP_DATA` tables and needs the app to hold `SNOWFLAKE.CORTEX_USER`; without it the panel shows a "not available in this installation" message with the grant to run.

## Live reference deployment
Region-scoped organization listing (`ORGDATACLOUD$INTERNAL$SALES_360_ORG`), 3 regions:

| Region | App URL |
|--------|---------|
| North America | https://mrzht4-sfsenorthamerica-dfreriks-aws1-w2.snowflakecomputing.app |
| EMEA | https://ab3ite-sfseeurope-dfreriks-eu-demo.snowflakecomputing.app |
| APAC | https://abhbbd-sfseapac-sap-data-product-demo.snowflakecomputing.app |

> URLs are the internal reference deployment; consumers get their own URL on install.

## Presales kit

The kit is published in [`presales_kit/`](presales_kit/) (8 files; all data is synthetic). The builders write to
`~/Documents/SAP/Presales_Kits/Sales_360_Presales_Kit/`; copy the result into `presales_kit/` and commit after a rebuild.

| File | What it is |
|---|---|
| [`00_Presales_Overview.pptx`](presales_kit/00_Presales_Overview.pptx) | Overview deck for the customer conversation |
| [`00_START_HERE.docx`](presales_kit/00_START_HERE.docx) | What is in the kit and the order to use it |
| [`01_Management_Summary.docx`](presales_kit/01_Management_Summary.docx) | One-page business summary |
| [`02_Demo_Scripts_by_Persona.docx`](presales_kit/02_Demo_Scripts_by_Persona.docx) | Click-by-click demo scripts for each persona |
| [`03_SE_Quick_Start.docx`](presales_kit/03_SE_Quick_Start.docx) | Get the demo running fast |
| [`05_Architecture_and_Install.docx`](presales_kit/05_Architecture_and_Install.docx) | Architecture and installation detail |
| [`06_Setup_and_Access.docx`](presales_kit/06_Setup_and_Access.docx) | Accounts, the Native App listing and access |
| [`SAP_Sales_360_Walkthrough.mp4`](presales_kit/SAP_Sales_360_Walkthrough.mp4) | Narrated walkthrough video |

## Usage attribution

Every Snowflake session the Native App opens is tagged, so its use can be tracked in the account's own query history.
The server (`service/app/server/src/services/snowflake.ts`) runs `ALTER SESSION SET QUERY_TAG` on connect with:

```json
{"wm":"sf_solutions","uc":"sap_sales_360","v":"V1","dep":"native_listing","cmp":"app_server"}
```

`uc` names the app, `dep` the deployment (`native_listing` inside the Native App) and `cmp` the component. The agents `SAP_SALES_360_AGENT` and `SAP_SALES_360_QLIK_AGENT` and the `SAP_SALES_360` database also
carry the object tag `MFG_ADMIN.USAGE.WC_USE_CASE`, which covers work without a session tag (dynamic-table refreshes,
agent calls from Snowflake CoWork). To see usage:

```sql
SELECT DATE_TRUNC(day, START_TIME)::DATE AS day, COUNT(*) AS queries, COUNT(DISTINCT USER_NAME) AS users
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE TRY_PARSE_JSON(QUERY_TAG):uc::STRING = 'sap_sales_360'
  AND START_TIME >= DATEADD(day, -30, CURRENT_TIMESTAMP())
GROUP BY 1 ORDER BY 1;
```

The tag is attribution, not enforcement, and `ACCOUNT_USAGE` lags by up to about 45 minutes.

## Security notes
- No credentials committed. Scripts read key-pair connections from
  `~/.snowflake/connections.toml` by name; `.gitignore` excludes `*.p8`, `.env`, `connections.toml`.
- L0 SAP BDC products are read-only zero-copy shares.

## Sibling projects
`sap-bdc-finance-360` · `sap-bdc-supply-chain-360` · `sap-bdc-people-360`
