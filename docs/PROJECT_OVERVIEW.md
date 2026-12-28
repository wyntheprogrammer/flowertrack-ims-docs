# Project Overview

**Last updated:** 2026-12-28<br>
**Application baseline:** [FlowerTrack IMS](https://github.com/wyntheprogrammer/flowertrack-ims), `main`  
**Documentation baseline:** [FlowerTrack IMS Documentation](https://github.com/wyntheprogrammer/flowertrack-ims-docs), `main`

## Project name

**FlowerTrack IMS** — Flower Shop Inventory Management System.

## Purpose

FlowerTrack IMS is a Laravel web application for managing flower-shop operations. It provides operational tools for Admin/Supplier staff, a separate Client storefront, and delivery-personnel workflows.

The application is implemented beyond the original UI-planning stage. The current codebase includes catalog and inventory management, batches, spoilage observations and forecasting, clients, orders, delivery, sales and payments, reports, user access, audit history, and customer-facing shopping workflows.

## User-facing areas and roles

### Admin and Supplier

The operational panel supports dashboard monitoring and the management of flowers, inventory, batches, spoilage, clients, orders, deliveries, sales/payments, reports, users, and audit records. Exact route and role boundaries are maintained in [Modules](MODULES.md) and enforced by application authorization.

### Client storefront

The Client experience is a separate ecommerce-style storefront. Current routes cover catalog browsing and product details, sign-in, cart, checkout/order submission, order confirmation and history, order tracking, payment history, private order photos and profile workflows.

### Delivery Personnel

Authorized delivery personnel have a separate assigned-delivery workflow for viewing deliveries, accessing delivery proof where permitted, and recording delivery actions. They do not receive unrestricted Supplier/Admin operational access.

## Platform and technology

- Laravel 13 application; `composer.json` declares PHP `^8.3` and Laravel Framework `^13.17`.
- Blade, JavaScript, CSS, Vite, and the project's declared npm dependencies provide the web interface and frontend build.
- MariaDB/MySQL is the supported local database path documented for the XAMPP Windows setup.
- Python forecasting is invoked by Laravel through a local process/JSON integration. It is not a separate network microservice.
- Inventory movements update daily observations. The next ordinary movement can fill earlier gaps for that batch. Opening Spoilage Prediction or running `php artisan spoilage:train` also checks completed days. Login and logout only record authentication activity in this context. Eligible live drafts can affect forecasts today.

Check the committed dependency manifests and actual installed runtime on the target device; historical local version numbers are not deployment guarantees.

## Core business boundaries

- Product types are loose **Stems** and supplier-made finished **Bouquets**. Bouquet sales deduct finished bouquet stock; no component-stem BOM or in-house assembly is implied.
- Orders start Pending. The current application creates inventory reservations during order placement. Reservations reduce available-to-allocate stock but do not reduce physical On-Hand.
- Physical stock is issued only on actual pickup completion or successful delivery, not merely on order placement, payment, preparation, or dispatch.
- Each order accepts one exact full payment; partial, split, installment, underpaid, and overpaid payments are not supported.
- Delivery fees are database-configured and the fee used is snapshotted on each order.
- The flower chart uses a shared stem forecast. Seven-day batch estimates can differ by receipt age when earlier observations support the adjustment.
- Actual spoilage is recorded as an inventory Stock-Out movement. Forecasts are advisory and never deduct stock or mark a batch spoiled automatically.
- Current inventory-batch and daily-observation schemas do not contain harvest-date or expiry-date columns.

See [Business Logic](BUSINESS_LOGIC.md) for the complete approved rules and known code discrepancies.

## Scope and acceptance boundaries

The committed application contains the workflows described in [Modules](MODULES.md), but code presence alone does not prove every browser flow, real-world forecasting result, or production deployment has been accepted.

Known application gaps include:
1. Pickup stock-out can occur too early when a paid pickup order is completed before actual collection is confirmed.
2. A refund after stock-out does not automatically create a compensating inventory-restoration movement.
3. Remaining browser acceptance, real-data forecasting evaluation, and deployment/release readiness must be verified separately.

These are documented as gaps, not as approved changes to the business rules. Consult [Development Plan](DEVELOPMENT_PLAN.md) for prioritized remaining work.

## Development and documentation approach

- Treat application `main`, committed migrations, routes, services, and tests as the authority for implemented behavior.
- Treat approved business rules as the authority for intended behavior when the code has a known defect; document the discrepancy rather than redefining the rule to match the defect.
- Keep executable PHP, Blade, JavaScript, migrations, and tests in the application repository. Keep project explanations, requirements, architecture, workflows, setup instructions, and progress history in this documentation repository.
- [Install FlowerTrack](SETUP_GUIDE.md) or [update an older installation](SETUP_GUIDE.md#pull-the-latest-version).
- Preserve useful dated decisions as history, but do not mistake historical prototype notes or old “next task” entries for current status.
