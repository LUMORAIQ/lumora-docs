# LUMORA · Technical audit and MVP completion

**28 December 2026** · Local candidate branch `feature/lumora-mvp` · Portfolio release candidate v0.1

## Scope and baseline

Reviewed the complete text tree of LUMORAIQ/lumora-api at main commit `4285a36b12e71f2211642bfb52fcab7838650ce6` and the documentation repository (MVP, modules, roadmap, architecture, database design and README). The documentation tree also contains two existing architecture images, preserved unchanged. No Angular workspace existed in the inspected API or docs trees, and no separate accessible Angular repository was located. Local changes on Francella's own computer were not accessible.

## Findings and remediation

| Area | Original finding | MVP remediation |
|---|---|---|
| Domain and database | 10 core entities and SaleType; ERD stale, no targets | Preserve model, add tenant-owned departments, unique inventory pairs and monthly KPI target |
| REST | Nine CRUD controllers and login; little validation, client provided foreign IDs | Validated DTOs, scoped relationships and IDs, problem details, user creation repaired |
| Security | JWT + BCrypt present, but no real role enforcement or tenant isolation; fixed key, local DB password and demo account | Environment-variable secrets, role authorization, scoped DB queries, optional demo/bootstrap, reject disabled accounts |
| Sales | Header and items separately writable, totals accepted unchecked | Transactional sale + lines, totals derived server-side, batch import all-or-nothing |
| Analytics | No real dashboard or KPI calculation endpoints | Real KPI calculations, equivalent prior-period comparison, store ranking, daily data, stock alerts, monthly goal |
| Frontend | No Angular project on inspected branches | Standalone Angular 22, real API, responsive navigation with CRUD, sales, report, KPI management, login and RBAC |
| Data | Startup seed was incomplete against non-null constraints | Explicit demo profile with synthetic retail data and isolated secondary company; operator-controlled non-demo provisioning |
| Documentation | Swagger promised but missing; ERD had outdated fields | Springdoc/OpenAPI, runbook, migration note, updated data model |
| Quality | One context-load test | HTTP integration tests for auth, roles, cross-tenant access, totals and import rollback; frontend CSV tests and production build |
| Delivery | No Docker or CI in inspected API tree | Dockerfiles, local PostgreSQL Compose, test/build GitHub workflow |

## MVP functional acceptance

- Sign in as a company admin, manager or reader and access only own company data.
- Display dashboard based on actual persisted sales; filter by date and store; compare revenue, transactions and average ticket with equal-length prior period.
- See current stock exceptions and rank stores. Export the dashboard and print an executive report.
- Create, update and remove operation data via forms; validate input, handle missing records, duplicated records and FK conflicts.
- Record a sale with multiple lines; update/delete it transactionally; import CSV preview and all-or-nothing JSON batch.
- Set one revenue target per company/month; view gross revenue progress.
- Manage company information and departments/users according to permissions; fixed roles are shared read-only platform definitions.
- Run a demo without PostgreSQL (H2) or use a new PostgreSQL local database. No AI provider or payment needed.

## Design

Navy, blue, cyan and white. Inter self-hosted, responsive sidebar, KPI cards, comparison indicators, real-data chart, executive report, inventory exception table, forms with validation, read-only and loading/error states. Spanish UI, English source/documentation.

## Tests and verification

- Backend Java 21 / Spring Boot 4.1: Maven verify: 3 HTTP integration scenarios passed against H2; the same 3 scenarios passed against PostgreSQL 17.12. These cover authentication, role enforcement, tenant isolation, user creation/disablement, stock validation and uniqueness, derived sale totals and import rollback.
- Frontend Angular 22: production build (Angular 22.3.4) and all 3 CSV unit tests passed.
- The standalone packaged JAR was started in demo mode and its real Angular UI tested in Chromium: login, dashboard, period filters, store create/edit/delete, catalog, sale creation, KPI update, report CSV export and mobile navigation all passed. Desktop and 390px mobile layouts were visually checked.
- A fresh standalone PostgreSQL runtime was verified; Docker Compose and GitHub Actions were configured but have not been executed here. Local deployment and legacy migration must be validated on the owner's actual environment. The current development profile uses Hibernate schema update; data migration must be reviewed on the actual database.

## Product boundaries (not hidden)

The original MVP excludes generative AI, microservices, Kafka, Python ETL, cloud deployment, notifications and mobile-native development. The executive summary is a transparent rules engine. It does not invent shrinkage, HR, margin or IT metrics for which there are no source records. Data for suppliers, products, stores and inventory may be edited; sales history doesn't mutate inventory snapshots. The dashboard currency is EUR. Tenant-level company onboarding/deletion and permission role definitions are operator tasks. For production: managed database backups, schema migrations, rate limiting, audit events, pagination/aggregate query optimization for large data, observability, TLS, stronger token lifecycle and penetration testing.

## Development priorities after acceptance

1. Merge release candidate after local review/CI. Rotate previously exposed secrets; validate existing database migration.
2. Launch local PostgreSQL demo and run acceptance with a clean database.
3. Validate the configured CI PostgreSQL job and choose deployment infrastructure.
4. Add optional cost/margin, procurement, inventory movements, HR and IT data domains only when their data contracts are defined.
5. Add AI assistant with scoped evidence and provider choice, budget, token limits and user authorization; keep the rules-based report available offline.

The LUMORAIQ organization installation has now been authorized and creation of feature branches verified. The release candidate is prepared for review on feature/lumora-mvp, not directly on main. No changes are to be made to production or main until the owner reviews the proposed changes.
