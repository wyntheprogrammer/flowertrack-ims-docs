# System Architecture

**Last updated:** 2026-12-28<br>
**Application source of truth:** [wyntheprogrammer/flowertrack-ims](https://github.com/wyntheprogrammer/flowertrack-ims) `main`  
**Documentation repository:** [wyntheprogrammer/flowertrack-ims-docs](https://github.com/wyntheprogrammer/flowertrack-ims-docs)

## 1. Architecture overview

FlowerTrack IMS is implemented as a **server-rendered Laravel application**. Laravel owns the web request lifecycle, authentication, authorization, validation, business workflows, database transactions, and JSON data endpoints. Blade renders the pages, while JavaScript enhances the interfaces and calls the application's same-origin routes.

The application has three user-facing areas:

- **Supplier/Admin Panel** — catalog, inventory, batches, orders, deliveries, sales and payments, clients, spoilage forecasts, reports, users, and audit trail.
- **Client Storefront** — public catalog and product details, sign-in, cart, checkout, order history and tracking, payment history, and profile.
- **Delivery Personnel Area** — assigned deliveries, delivery details, proof access, and delivery actions.

This is one Laravel application with role-protected route groups and shared business services. It is **not** a separate frontend application, a microservice system, or a client/server API split.

## 2. Technology and runtime

| Concern | Current implementation |
|---|---|
| Server framework | Laravel 13 application; Composer constraint is `laravel/framework: ^13.17` |
| Runtime | PHP `^8.3` |
| Relational database | MySQL-compatible database through Laravel's database layer; the documented local environment uses MariaDB |
| Server-rendered UI | Blade templates and Laravel layouts |
| Browser UI | HTML, CSS, JavaScript, Bootstrap 5, Bootstrap Icons |
| Tables and exports | DataTables Bootstrap integration, ExcelJS, jsPDF, and jsPDF-AutoTable |
| Frontend build | Vite with the Laravel Vite plugin |
| Spoilage modelling | Python process invoked by PHP; NumPy, pandas, SciPy, and statsmodels are pinned in `requirements.txt` |
| File handling | Public catalog photos and private delivery and payment photos served through [protected routes](MODULES.md#protected-image-routes) |
| Automated checks | PHPUnit / Laravel feature tests |

The frontend dependencies are installed through npm and compiled by Vite. Browser assets are not a separately deployed SPA. The exact installed package versions are determined by the committed lock files; version constraints in `composer.json` and `package.json` are not exact installed-version declarations.

## 3. Logical architecture

```text
Browser
  |
  | HTML page request / form submission / same-origin fetch
  v
Laravel web routes
  |
  +--> Authentication and session middleware
  |
  +--> Role / account-state authorization
  |
  v
Controllers
  |
  +--> Request validation and response shaping
  |
  v
Application services
  |
  +--> Business rules
  +--> Database transactions and row locking
  +--> Inventory, order, payment, delivery, and audit coordination
  +--> Python forecasting adapter (spoilage only)
  |
  v
Eloquent models and Laravel database layer
  |
  v
MySQL-compatible relational database

Laravel filesystem <---- catalog images and delivery proof files

SpoilagePredictionService
  |
  +--> SpoilagePythonService
          |
          +--> Configured local Python executable
                  |
                  +--> scripts/spoilage/*.py
                  +--> JSON input/output
```

### 3.1 Presentation layer

- Blade views live under `resources/views`, with shared layouts for supplier, client, and delivery interfaces.
- Supplier pages are grouped under `resources/views/supplier`; client pages and shared layouts are maintained separately.
- JavaScript and styles are maintained as frontend assets and bundled through Vite.
- JavaScript requests application routes for live table data and actions. The server remains authoritative; the browser must not supply trusted prices, totals, payment states, stock balances, or role permissions.
- DataTables is used for tabular interfaces. ExcelJS and jsPDF packages support client-side report/export presentation where implemented.

### 3.2 HTTP and application layer

- `routes/web.php` defines the public, client, authenticated, delivery, supplier, and admin route groups.
- Controllers under `app/Http/Controllers` coordinate HTTP requests and responses. Client controllers are in `Client`; operational controllers are in `Supplier`.
- Form request classes and controller/service validation establish input boundaries.
- Business workflows are implemented primarily in `app/Services`, rather than being treated as presentation logic.
- JSON data routes (for example, `/supplier/.../data`) provide records to the browser without introducing a separate API deployment.

### 3.3 Domain and persistence layer

- Eloquent models are in `app/Models`.
- Database structure is created and evolved by Laravel migrations in `database/migrations`.
- Relational data is persisted in the configured MySQL-compatible database.
- Multi-record business operations use database transactions and, where needed, row locks to protect stock, reservations, payments, and account state.
- Inventory and finance operations use operation records, request keys, snapshots, and ledger-style records to make important writes traceable and retry-safe.
- The database is the source of truth for operational records. Browser-side arrays or rendered values are not authoritative.

## 4. Main application components

### 4.1 Authentication, accounts, and access control

- `AuthController` handles sign-in, sign-out, and password-change flows.
- `User` represents authenticated accounts. Client identities are associated with user accounts through the client domain model.
- Operational roles include **Admin**, **Supplier**, and **Delivery**; the storefront uses the **Client** role.
- Route middleware enforces authentication, active-account state, required password changes, current account session, and role access.
- Supplier routes are available to Admin and Supplier roles, with sensitive operations (such as reports, user management, and audit trail) restricted to Admin.
- Delivery personnel are limited to their assigned delivery records.
- Client storefront routes use storefront session handling; authenticated order, payment, tracking, and profile pages require the Client role.
- Account services protect credential handling and account-state changes. Passwords and other credentials must not be exposed in browser DTOs or audit snapshots.

Relevant implementation locations: `app/Http/Middleware`, `app/Services/UserService.php`, `app/Services/ClientService.php`, and `routes/web.php`.

### 4.2 Catalog and pricing

- `Flower` is the catalog item model and supports the implemented product types **Stem** and **Bouquet**.
- `FlowerPrice` stores the active sales price separately from the catalog item.
- Supplier/Admin catalog management and the client storefront use the same persisted catalog records.
- Product images are stored through Laravel's filesystem configuration; database records hold the relevant image path/metadata.
- Finished bouquets are treated as stocked and sold products. The current model does not implement a bill of materials or automatic deduction of component stems for bouquet sales.

### 4.3 Inventory and batches

The inventory domain is coordinated by `InventoryService` and persisted through inventory batches, operations, movements, reservations, and unit settings.

- Stock receipts create batches and record the receiving quantity, receiving unit, conversion factor, and normalized stock quantity.
- Stem items support configured receiving-unit conversions. Finished Bouquet items use their own base unit rather than being converted into stems.
- Batch receipts retain the conversion snapshot used at the time of receipt; changing future unit settings does not rewrite historical receipt factors.
- Physical stock, active reservations, and available stock are distinct values.
- Customer orders reserve stock. Reservations are not physical stock deductions.
- Manual stock-out is restricted to supported non-customer reasons such as other use and spoilage; customer-order stock-out is performed through order fulfillment.
- Batch allocation follows FIFO by received date and ID unless an explicitly supported batch override is supplied.
- Inventory operations use request keys and payload fingerprints to safely replay matching retries and reject a reused key with different content.
- Movement records preserve the stock ledger, including corrections and operational adjustments.

Key implementation: `InventoryService`, `InventoryBatch`, `InventoryOperation`, `InventoryMovement`, `InventoryReservation`, and `InventoryUnitSetting`.

### 4.4 Orders and fulfillment

- `OrderService` creates and manages orders, validates order contents, calculates server-owned totals, and reserves stock in the order transaction.
- Order items retain commercial snapshots so later catalog or price changes do not rewrite an existing order.
- Pickup and delivery are separate fulfillment paths.
- Delivery fulfillment is coordinated by `DeliveryService`; pickup fulfillment is coordinated by `OrderService`.
- At successful fulfillment, the reservation is consumed, inventory batches are issued through `InventoryService`, and a sales record is created.
- Order history records status changes. Delivery history separately records delivery actions.
- Cancellation before stock issue releases the active reservation rather than creating a physical stock deduction.

**Approved stock-out rule:** customer stock must be deducted only when the customer actually collects a pickup order or a delivery is successfully completed. Payment confirmation, processing, readiness, or dispatch alone is not proof of fulfillment.

**Implementation item to keep visible:** the current pickup completion path must be reviewed so that payment confirmation cannot complete a pickup before actual customer collection. The approved rule above remains the business requirement even if a current code path does not fully enforce it.

### 4.5 Sales, payments, and refunds

- `SalesPaymentService` owns price updates, payment recording, payment confirmation, and refund recording.
- The current payment methods are Cash, GCash, and Bank Transfer. Non-cash methods require a reference.
- An order accepts one full payment record; the server verifies the amount against the order total.
- Recording a pending payment does not issue inventory or create a sale. Confirmation is a financial event and must not itself be treated as proof that goods were handed over.
- `OrderPayment`, `FinanceOperation`, `PaymentRefund`, and `SalesRecord` preserve the payment and sales history.
- Refunds are recorded as separate ledger entries against the original payment. The original payment and sale history are retained.
- Reports calculate net sales using recorded refunds.

**Implementation item to keep visible:** a refund after stock has already been issued needs an explicit, traceable return/restock workflow. The current refund service does not automatically restore physical inventory for every post-fulfillment refund. Do not rewrite or delete the original stock-out movement to simulate a return.

### 4.6 Delivery management

- `DeliveryService` creates and manages delivery records, assignments, delivery actions, delivery history, and successful delivery completion.
- Supplier/Admin users manage deliveries; Delivery users are restricted to records assigned to them.
- Delivery proof files are handled through Laravel's filesystem layer. The service returns authorized proof access without exposing raw storage paths.
- Delivery fee configuration is managed separately through `DeliveryFeeService`; the applicable fee is stored as part of the order's financial snapshot.
- Successful delivery completion coordinates reservation fulfillment, stock issue, sale creation, delivery completion, and order completion within the business transaction.

### 4.7 Spoilage observations and forecasting

Spoilage forecasting is an integrated feature of the Laravel application, not a separately deployed prediction microservice.

Inventory movements update daily observations. The next ordinary movement can fill earlier gaps for that batch. Opening Spoilage Prediction or running `php artisan spoilage:train` also checks completed days. Login and logout only record authentication activity in this context. Eligible live drafts can affect forecasts today.

Each bouquet has a primary stem for forecasting. Multiple bouquets can share that stem. Each batch captures its stems-per-bouquet count. The system converts opening and spoiled quantities to stem equivalents for modeling only. It deducts physical stock in the product’s own unit.

- `BatchObservationService` records daily batch observations and maintains the observation history used for model input.
- `BatchDayClosingService` supports daily observation closing/completeness.
- `SpoilagePredictionService` prepares consistent database snapshots, checks whether saved predictions still match their inputs, coordinates training/refresh, and persists prediction records.
- `SpoilagePythonService` invokes the configured Python executable through Symfony Process. PHP and Python exchange structured JSON; Python does not connect directly to the application database.
- Python dependencies are pinned in `requirements.txt`. In `scripts/spoilage`, `training_capacity.py` reports CPU and available memory, `predict.py` trains and forecasts, `batch_age.py` learns receipt-age factors and adjusts supported days, and `predict_many.py` runs a shared forecast per requested stem with separate seven-day batch paths.
- The browser coordinates training waves and forecast refresh through `resources/js/supplier/spoilage-prediction.js`. The shared loader in `resources/js/loading.js` updates the same popup throughout the operation.
- The forecasting implementation includes the Flower ARIMA model and a historical fallback method. Insufficient data is represented as unavailable rather than fabricated output.
- Saved daily forecast paths are presented through Daily, Weekly, Monthly, and Yearly views. These are views over persisted forecast data, not four independent model runs.
- Forecast records are associated with input/model signatures so changed inventory, observation history, or model code can invalidate stale results.

The configured Python executable and its required libraries must be available in the deployment environment. This is a runtime dependency of the spoilage feature, not a requirement for ordinary catalog, order, or inventory requests.

### 4.8 Dashboard, reporting, and audit

- `DashboardService` supplies dashboard metrics from application data.
- `ReportService` builds report datasets from persisted orders, sales, payments, refunds, deliveries, clients, and inventory. Report reads do not create operational records.
- `AuditService` records safe, allowlisted changes and request outcomes in `audit_events`; request-level auditing is integrated through middleware.
- Audit data is intended to support traceability without recording passwords, tokens, or other credentials.
- Reports and the audit trail are restricted to Admin access in the current route configuration.

## 5. Important data and workflow boundaries

| Boundary | Architectural responsibility |
|---|---|
| Browser to Laravel | Send user intent and validated input; never treat browser totals, roles, or stock values as authoritative |
| Controller to service | Controllers handle HTTP concerns; services enforce business rules and coordinate domain operations |
| Service to database | Use transactions, locks, constraints, and idempotency where concurrent or repeated writes could affect business integrity |
| Order to inventory | Order placement creates reservations; successful fulfillment consumes reservations and issues stock |
| Payment to fulfillment | Payment confirmation verifies payment; actual pickup/delivery completion establishes fulfillment |
| Laravel to Python | PHP prepares input and invokes a configured Python process using JSON; Python returns model results and does not own persistence |
| Application to file storage | Store files through Laravel's filesystem abstraction; authorize access before returning private proof files |
| Operational data to reports | Reports read persisted business records and calculate summaries; they do not replace source ledgers |

## 6. Repository map

| Path | Responsibility |
|---|---|
| `app/Http/Controllers` | HTTP controllers, grouped into Client and Supplier areas |
| `app/Http/Middleware` | Request auditing, account/session checks, password and role enforcement |
| `app/Services` | Business workflows and cross-domain coordination |
| `app/Models` | Eloquent domain and persistence models |
| `app/Rules` | Reusable validation rules |
| `app/Support` | Shared support logic such as money handling |
| `bootstrap/app.php` | Laravel routing, middleware aliases, and exception configuration |
| `routes/web.php` | Web routes and access boundaries |
| `resources/views` | Blade pages and layouts |
| `resources/js`, `resources/css` | Browser-side behavior and styling |
| `database/migrations` | Relational schema history |
| `database/seeders` | Development/demo and initial data seeding |
| `scripts/spoilage` | Python training and prediction scripts |
| `tests/Feature` | Feature and backend workflow tests |
| `config/spoilage.php` | Spoilage runtime and model configuration |

## 7. Deployment and configuration notes

- Configure the PHP version, database connection, application key, session, cache, filesystem, and mail settings through the normal Laravel environment/configuration process.
- Run Composer installation and Laravel migrations as part of environment setup and deployment.
- Install npm dependencies and build Vite assets for the target environment.
- Configure the Python executable path and install the pinned dependencies from `requirements.txt` if spoilage training/forecasting is enabled.
- Configure Laravel filesystem disks and public/private file access appropriately for catalog images and delivery proof.
- Keep secrets and environment-specific values out of source control.
- The committed application describes the application runtime, but does not establish a particular production host, reverse proxy, queue topology, object-storage provider, or cloud architecture. Those deployment choices should be documented only when selected and verified.

## 8. Architecture maintenance rules

1. Treat the application repository's committed `main` branch as the implementation source of truth.
2. Update this document when routes, services, persistence responsibilities, runtime dependencies, or integration boundaries materially change.
3. Keep approved business rules distinct from known implementation defects. Document a defect as a gap; do not redefine the business rule to match it.
4. Do not describe Python forecasting as a microservice unless the implementation is deliberately redesigned and deployed as one.
5. Do not describe the client storefront as a separate SPA or the reporting layer as a separate backend.
6. Use [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) for the detailed table and relationship reference, and [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md) for the complete operational rules and status behavior.
