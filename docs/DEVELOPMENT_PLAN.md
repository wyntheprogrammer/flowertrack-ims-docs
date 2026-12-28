# Development Plan

**Current plan review — 2026-12-28**

## 1. Current project state

The [older checkout upgrade](SETUP_GUIDE.md#update-without-losing-records) and [first installation](SETUP_GUIDE.md) are separate procedures. Validate age adjustments against actual shop receipts before drawing conclusions about model accuracy. The local presentation uses synthetic spoilage patterns.

The original UI-first roadmap has evolved into an implemented Laravel application. The phase descriptions retained below are historical planning context and must not be read as evidence that all current work is still pending.

- Supplier/Admin operational modules and their backends are present in application `main`: Dashboard, Flower Management, Inventory, Batch, Spoilage Prediction, Client Management, Orders, Deliveries, Sales/Payments, Reports, User Management, and Audit Trail.
- The Client Storefront routes cover catalog, product detail, sign-in, cart, checkout, order confirmation/history, tracking, payment history, and profile.
- Delivery Personnel routes cover assigned delivery listing, details, proof access, and delivery actions.
- Daily observations, movement and prediction catch-up, Python forecasting, saved prediction refresh, and Dashboard current-risk alerts are implemented.
- The detailed current route, service, and role map is in [MODULES.md](MODULES.md). Business behavior is in [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md).

“Implemented” means the application contains the corresponding route/controller/service workflow. It does not mean all production, real-data, browser, or deployment acceptance has been completed.

## 2. Priority remaining work

| Priority | Work | Required outcome |
|---|---|---|
| 1 | Pickup fulfillment integrity | Ensure payment confirmation cannot complete pickup without an explicit actual-collection action; add regression tests for payment-before-pickup, actual collection, and duplicate completion |
| 2 | Post-fulfillment refund/restock | Design and implement a traceable return/restock movement after stock has been issued; preserve original stock-out, sale, payment, and refund history |
| 3 | Forecast browser acceptance | Verify unchanged refresh, changed stock/history refresh, and unavailable/insufficient-data results in a real browser against the intended database/runtime |
| 4 | Export and responsive acceptance | Verify any remaining PDF/Excel exports and mobile/table behavior; record only checks actually performed |
| 5 | Forecast real-data evaluation | Evaluate representative operational data with held-out periods and document limitations; synthetic/demo data alone is not evidence of predictive accuracy |
| 6 | Deployment readiness | Confirm hosting, PHP/database configuration, Python executable/dependencies, filesystem access, cache/timeouts, secrets, backup/restore, security, and operational procedures |

The order above prioritizes data integrity and known business-rule gaps before release polish. It does not authorize unrelated scope expansion.

## 3. Deferred or excluded scope

Unless the project owner explicitly approves a change, do not add:
- Bouquet assembly, production recipes, or bill-of-materials stem deduction.
- Physical inventory counting/adjustment workflows.
- GPS tracking or live map tracking for deliveries.
- Public self-registration.
- A periodic/date-based daily-observation scheduler.
- External Python prediction microservices or separate SPA/API deployments.
- New operational-user fields or schema changes inferred only from old prototype notes.

## 4. Working and documentation rules

1. Treat the application repository's committed `main` branch as the implementation source of truth.
2. Before changing a module, inspect the current route, controller, service, model, migration, tests, and relevant documentation.
3. Preserve approved business rules even when the current code has a known defect; document the defect and test the intended behavior.
4. Keep UI, backend, browser acceptance, real-data evaluation, and deployment status separate. A passing service test does not prove production browser acceptance.
5. After each approved implementation goal, update the relevant Markdown documentation first, then provide the application build/check and push steps when application code changed.
6. Do not advance to the next project goal until the owner requests it.
7. Preserve historical decisions, but clearly mark superseded notes so they cannot be mistaken for current instructions.

## 5. Historical roadmap

The following phases preserve the original project plan. They are background history, not a claim that the listed work remains unimplemented.

- **Phase 0 — Requirements and documentation:** requirements, modules, roles, business rules, and documentation.
- **Phase 1 — Environment setup:** PHP, Composer, Laravel, Node/npm, database, editor, repositories, and local startup.
- **Phase 2 — Shared UI foundation:** layouts, Bootstrap, design tokens, typography, tables, forms, and responsive rules.
- **Phase 3 — Supplier/Admin UI:** Dashboard, Flower, Inventory, Batch, Spoilage, Clients, Orders, Deliveries, Sales/Payments, Reports, Users, Audit.
- **Phase 4 — Client storefront:** catalog, cart, orders, tracking, payments, and profile.
- **Phase 5 — UI review:** desktop/mobile, navigation, interactions, and visual consistency.
- **Phase 6 — Backend/database:** schema, models, migrations, controllers, validation, services, and authorization.
- **Phase 7 — Integration/algorithms:** connect workflows and implement forecasting.
- **Phase 8 — Testing/hardening:** functional, authorization, responsive, security, performance, and backup/recovery checks.
- **Phase 9 — Deployment:** production configuration, deployment, verification, and operations documentation.

## 6. Change control

When the owner approves a material scope or business-rule change, update the current baseline in [REQUIREMENTS.md](REQUIREMENTS.md), [MODULES.md](MODULES.md), [WORKFLOWS.md](WORKFLOWS.md), and [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md) as applicable. Record dated implementation checkpoints in [DEVELOPMENT_PROGRESS.md](DEVELOPMENT_PROGRESS.md) and [CHANGELOG.md](CHANGELOG.md) without deleting useful history.

