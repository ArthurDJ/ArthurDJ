# Jack Deng

Software Engineer · Backend & Data, based in California. Most of my work is on the backend and data side: ERP integrations, data pipelines, and the internal tools people run their day on.

Portfolio, project write-ups and blog: **[jackdeng.cc](https://www.jackdeng.cc)**

## What I work on

Software engineer (backend) at Value Windows & Doors since January 2024 (official title: ERP Specialist):

- Designed and built three production systems on .NET 10 / ASP.NET Core as the sole engineer, from architecture and data model to deployment and operations: an internal data hub (66 pages, 65 API modules) used by 30+ staff, and two B2B customer portals serving ~200 customers.
- Built the integration layer between NetSuite (SuiteQL) and SQL Server: scheduled sync jobs with run locking, daily cross-system reconciliation and pre-submit duplicate-order checks, replacing ~150 hours a month of manual work (~80%).
- Rebuilt three legacy services as one system and cut over in 7 days; shipped 540+ production releases through a deploy pipeline that backs up, smoke-tests and rolls back automatically on failure.
- Supported colleagues on the Databricks + dbt data platform; built 60+ dbt models for the purchasing and supply-chain domain.

That code is private, so the write-ups are on my site.

## Selected projects

- [DataHub](https://www.jackdeng.cc/en/projects/data-hub): internal data hub on .NET 10 that replaced three older services. It sends a discrepancy report every day and stops duplicate orders before they are submitted.
- [B2B Customer Portal](https://www.jackdeng.cc/en/projects/b2b-customer-portal): customers check stock and their own prices and order online; approved orders go into the ERP with no re-keying.
- [Order Tracking Portal](https://www.jackdeng.cc/en/projects/order-tracking-portal): customers check order status, production progress, invoices, payments and lead times.
- [ERP migration to NetSuite](https://www.jackdeng.cc/en/projects/erp-migration): four months, C# and Python, plus the scripts that keep the two systems in step.
- [Manufacturing analytics platform](https://www.jackdeng.cc/en/projects/enterprise-manufacturing-analytics): the Databricks + dbt platform behind the manufacturing, inventory, sales and workforce reports. I support colleagues on it and built the purchasing and supply-chain models.
- [jackdeng.cc](https://www.jackdeng.cc/en/projects/jackdeng-hub) ([source](https://github.com/ArthurDJ/jackdeng-hub)): Next.js 16 and Payload CMS 3 in one app, Supabase Postgres, Vercel, English and Chinese.

Open source:

- [flight-trip-planning](https://github.com/ArthurDJ/flight-trip-planning): a Claude skill for deciding which flight to book when the cheapest one may be the wrong choice.
- [rental-search](https://github.com/ArthurDJ/rental-search): a Claude skill that ranks rental listings by rush-hour commute, true monthly cost, availability and scam checks.

**Stack:** C# / .NET, ASP.NET Core, Python, SQL (SQL Server, PostgreSQL), NetSuite / SuiteQL, Databricks, dbt, TypeScript, React, Vue, Next.js

## Recent writing

- [Each layer assumes the one in front has failed](https://www.jackdeng.cc/en/blog/each-layer-assumes-the-last-failed) (Nov 2026)
- [The redirect I explained away: mobile LCP 3.8 s → 2.2 s](https://www.jackdeng.cc/en/blog/the-redirect-i-explained-away) (Nov 2026)
- [One app, one deploy: running a CMS inside Next.js](https://www.jackdeng.cc/en/blog/one-app-one-deploy) (Oct 2026)
- [Migration notes said "off by at most one." It was two days.](https://www.jackdeng.cc/en/blog/from-sql-server-to-databricks) (Sep 2026)

More at [jackdeng.cc/en/blog](https://www.jackdeng.cc/en/blog).

## Contact

[Email](mailto:dj3013158@gmail.com) · [LinkedIn](https://www.linkedin.com/in/jie-jack-deng) · [jackdeng.cc](https://www.jackdeng.cc)
