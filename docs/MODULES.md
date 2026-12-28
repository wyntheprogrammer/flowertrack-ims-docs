# System Modules

**Current application module map — 2026-12-28**

The following reflects the routes, controllers, and services in the committed FlowerTrack application `main` branch. The detailed dated specifications retained below are historical design/approval notes; a statement in an older section that a module is only a prototype or has no backend must not override this current implementation map.

Inventory movements update daily observations. The next ordinary movement can fill earlier gaps for that batch. Opening Spoilage Prediction or running `php artisan spoilage:train` also checks completed days. Login and logout only record authentication activity in this context. Eligible live drafts can affect forecasts today.

Each bouquet has a primary stem for forecasting. Multiple bouquets can share that stem. Each batch captures its stems-per-bouquet count. The system converts opening and spoiled quantities to stem equivalents for modeling only. It deducts physical stock in the product’s own unit.

Opening Spoilage Prediction or using Refresh Daily Records starts the same popup. It checks daily records, trains changed stems and loads forecasts. The page shows the unadjusted flower chart and the saved batch risk separately. **View → Forecast method** indicates when batch age affected the result. See [batch risk](BUSINESS_LOGIC.md#batch-age).

The Dashboard unit selector switches between two charts from one snapshot. Inventory and Batches request movement history on demand. Local demonstration screens can resolve legacy client names through the current presentation profiles without rewriting sales or audit records.

## 1. Supplier/Admin modules

| Module | Current implementation | Main capabilities |
|---|---|---|
| Dashboard | Implemented | Summary data, charts, current High/Critical spoilage alerts, links to authorized prediction review |
| Flower Management | Implemented | Stem/Bouquet catalog, product images/details, status management, catalog data |
| Inventory Management | Implemented | Stock-In, manual Stock-Out, unit conversions/settings, reservations, movement ledger |
| Batch Management | Implemented | Batch listing/details, storage metadata, quantity-derived status, history |
| Spoilage Prediction | Implemented | Stem ARIMA, receipt-age analysis, four flower views and seven-day batch advisories |
| Client Management | Implemented | Client records, status management, account-related actions |
| Order Management | Implemented | Order records, edits/actions, order history, stock reservations |
| Delivery Management | Implemented | Delivery creation/assignment/actions, proof, delivery history, fee setting |
| Sales and Payments | Implemented | Prices, payment record/confirmation, proof, refunds, sales records |
| Reports | Implemented | Admin-authorized read-only report data |
| User and Access Management | Implemented | Operational user records, roles/status, password resets |
| Audit Trail | Implemented | Admin-authorized audit event listing and details |

Supplier/Admin route group is under `/supplier` and is available to Admin and Supplier roles, with sensitive actions and modules nested behind Admin authorization. See `routes/web.php` in the application repository for the exact route boundary.

## 2. Client Storefront

The current `/shop` route group provides the following:

| Capability | Current route/controller responsibility |
|---|---|
| Storefront home and catalog | CatalogController |
| Product details | CatalogController |
| Client sign-in | AuthController client sign-in actions |
| Shopping cart | CartController |
| Checkout/order submission | CheckoutOrderController |
| Order confirmation and history | CheckoutOrderController / OrderHistoryController |
| Order tracking | OrderTrackingController |
| Payment history | PaymentHistoryController links each order to its details |
| Private order photos | OrderHistoryController checks the signed-in client’s order on every image request |
| Client profile | ProfileController |

Public catalog/cart routes are distinct from authenticated Client-only order, tracking, payment, and profile routes. The storefront route group uses storefront session middleware.

## 3. Delivery Personnel

The authenticated `/delivery` route group is restricted to the Delivery role. It provides assigned-delivery listing, detail, proof access, and delivery actions. DeliveryService filters the delivery user's data to records assigned to that user.

### Protected image routes

| Viewer | GET route |
|---|---|
| Admin or staff | `/supplier/deliveries/{delivery}/proof` and `/supplier/sales-payments/payments/{payment}/proof` |
| Assigned rider | `/delivery/deliveries/{delivery}/proof` and `/delivery/deliveries/{delivery}/payment-proof` |
| Client who owns the order | `/shop/orders/{order}/proof/{type}` where type is `delivery` or `payment` |

See [photo review by role](WORKFLOWS.md#review-payment-and-delivery-photos).

## 4. Cross-module services and responsibilities

| Service/domain | Responsibility |
|---|---|
| InventoryService | Batch receipts, unit conversions, reservations, stock issue, manual movements, and inventory ledger coordination |
| OrderService | Order validation, pricing snapshots, order lifecycle, reservation management, and pickup fulfillment |
| DeliveryService | Delivery assignment/actions, proof handling, successful delivery fulfillment, and delivery history |
| SalesPaymentService | Price changes, payment recording/confirmation, refunds, and financial operation records |
| DeliveryFeeService | Configured delivery fee and order fee snapshot support |
| BatchObservationService | Daily observation creation/rebuild from inventory activity |
| BatchDayClosingService | Completed-day observation catch-up and checkpoint coordination |
| SpoilagePredictionService | Model training coordination, input fingerprints, prediction planning/refresh, persistence, and forecast views |
| SpoilagePythonService | Executes Python forecasting scripts and validates JSON responses |
| ReportService | Read-only report data from persisted operational/financial records |
| AuditService | Safe audit snapshots and audit event recording |
| ClientService / UserService | Client and operational account management |

## 5. Role boundary summary

- **Admin:** full supplier administration plus Admin-only reports, user management, audit trail, refunds, password resets, and delivery-fee configuration.
- **Supplier:** operational supplier modules; cannot access Admin-only route groups/actions.
- **Delivery:** only assigned delivery records and permitted delivery actions.
- **Client:** storefront account workflows and own order/payment/profile information.
- **Public visitor:** public storefront catalog and permitted cart/sign-in pages.

## 6. Implementation and scope notes

- “Implemented” means a corresponding route/controller/service capability exists in the current application. It does not claim every production deployment, end-to-end browser scenario, or real-data validation is complete.
- Bouquet is a finished stocked product. The current model does not imply component-stem deductions or a bouquet assembly/BOM workflow.
- The approved customer stock-out rule is actual pickup collection or successful delivery. The current pickup completion path has a known trigger gap documented in [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md).
- Post-fulfillment refund restocking remains a known implementation gap; see [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md).
- Current database tables and relationships are documented in [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md). Architecture boundaries are in [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md).

---

## Historical module specifications and decisions

The sections below preserve the earlier detailed module/UI requirements and dated approvals. They are retained as design history, not as a reliable current implementation-status checklist. Where old descriptions conflict with the current module map above, the current map and committed application source take precedence.

## Historical detailed module specifications and dated decisions

The material below is retained from the previous document so the original owner-approved module/UI requirements and dated decisions remain available. It is historical context; the current application module map at the top of this file takes precedence where status or behavior has changed.


## Approved Dashboard spoilage alerts - 2026-11-18

- Wyn approved the current-only High/Critical risk integration, the reference-image redesign of only the alerts section, and removal of the redundant Dashboard Refresh button and visible Updated timestamp.
- Dashboard reads reuse the existing prediction input fingerprint and current-day cache checks. Stale, missing, insufficient-data, unsupported or invalid forecasts are excluded from alert counts; they are not treated as low risk. Reading the Dashboard does not run Python or save forecasts.
- The card uses existing fonts and Bootstrap Icons, an outlined green View predictions button, dynamic Critical/High counts and forecast range, and up to five highest-risk rows. Flower appears above batch code; estimated percentage appears above the quantity in Stem/Bouquet units, with a proportional decorative bar. Missing-forecast notice and compact coverage footer appear only when relevant.
- Existing eligibility, risk ordering, five-row limit, authorization, and units remain. All View/Review links use the existing authorized Spoilage Prediction route; there is no invented batch deep-link or unsupported action. Notification counts include all current High/Critical batches, not just the five displayed.
- Surrounding dashboard charts, summary cards, navigation and existing login/logout observation catch-up are preserved. Backend generatedAt remains in the data response; only the visible Updated line and manual page-refresh control were removed.
- Verification: Full regression: **142 passed / 1,857 assertions**; Dashboard suite: **14 passed / 227 assertions**. Production build, Pint and whitespace checks passed. Existing unresolved image-reference and large-chunk build warnings remain. Headless Chrome desktop and true 390px mobile emulation used isolated backend fixtures; mobile page width remained 390px with the table scrolling inside the card. No production stock fixtures were inserted, and these visual checks do not establish every real Python/MySQL browser flow.
- Application checkpoint: [`1181d06`](https://github.com/wyntheprogrammer/flowertrack-ims/commit/1181d067e99e65a47acb7da590a86035b71154e2) (verified on main).
- Next: remaining real-browser acceptance for automatic prediction refresh (unchanged reload, changed stock/history and unavailable forecasts), plus any outstanding exports/mobile checks. Client storefront and real-data evaluation/deployment remain later work. No new business scope is approved by this checkpoint.

## Live daily observations and user-activity catch-up - approved checkpoint, 2026-11-17

Steps 2 and 3 use live daily drafts and user-activity catch-up. Stock-In inserts one draft per batch and Philippine date; spoilage, actual pickup/delivery completion and other inventory movements rebuild that same day's values from the ledger inside the inventory transaction. Successful eligible Admin/Supplier login and logout verify missing completed days, including zero-movement days. Today stays a draft. There is no periodic/date-based scheduler; without eligible login/logout, catch-up waits.

Late changes invalidate derived history and rewind the checkpoint; a revision prevents advancing past a concurrent invalidation. Login/logout share the lock, process at most seven pending dates per event by default, and leave failures pending without blocking authentication. Failed, inactive, temporary-password, Client and Delivery accounts do not trigger catch-up. Existing business and prediction-eligibility rules are preserved. The prior Windows task is disabled and its installer/runner scripts are removed. See [Daily Observations](DAILY_OBSERVATIONS.md) for setup and review.

**Approved checkpoint:** [`bb8d9bb`](https://github.com/wyntheprogrammer/flowertrack-ims/commit/bb8d9bbbc989e8069587e78fefc364286c4fe468) is published on application main after Wyn's review/approval. Agent-run full regression: **137 passed / 1,760 assertions**; activity observation suite: **28 passed / 239 assertions**. No periodic observation scheduler remains; the prior local Windows task is disabled. This section supersedes older collector-only and timer-based descriptions below.

**Last updated:** 2026-11-18

## Storage-condition capture approved — 2026-11-17

- Wyn reviewed the storage workflow, requested dropdowns, and approved committing/pushing the application and updating this documentation.
- Stock-In requires actual storage condition. Stock-In and Batch Edit use Ambient/Chilled dropdowns; existing saved custom values are retained as an option when editing. Batch Edit permits Unknown (null). Backend validation remains required string, maximum 30 characters for new receipts; optional/nullable string, maximum 30 characters for metadata edits. The dropdown change does not add an enum restriction to the API.
- Inventory and Batch detail responses/display include storage. Receipt corrections display storage without editing it; changes to existing storage go through Batch Management.
- Storage is saved on the existing inventory_batches column and included in receipt/metadata snapshots, batch version checks and audit safe fields. Edits append zero-quantity metadata history and do not alter stock, reservations or historical daily observations. No migration or inferred legacy storage was added.
- Required repository setup installed Laravel Boost v2.10.4 and generated AGENTS.md/CLAUDE.md guidelines plus boost.json; dependency lock changes are included.
- Agent-run verification: full suite **109 passed / 1,467 assertions**; dedicated Batch suite **9 passed / 146 assertions**; Pint, Composer validation, production build and diff whitespace checks passed. Build retains the known image-reference and large-chunk warnings. Wyn's acceptance is for this storage UI/workflow, not a new claim of completed forecasting browser acceptance or real-world accuracy.
- Application checkpoint: [`3db137b`](https://github.com/wyntheprogrammer/flowertrack-ims/commit/3db137b3a12194d9ba8a56c7f76c5426492f39e9) (published and verified on main).
- **Next:** trustworthy completed-day observation collection and reconciliation, then reviewed day closing/catch-up. Dashboard current-risk alerts, final automatic-refresh browser acceptance, Client storefront and real-data/deployment validation remain separate work.
















## Current review and remaining work — 2026-11-16

This is the current task/status reference. Older dated UI-only milestones, pending-push notes and open decisions below are historical and must not override later confirmed work.

### Verified checkpoint

- Application `46e4145`: automatic Spoilage page refresh saved on main/origin. Dependency manifest/ignore checkpoint `f213583`.
- Owner full regression: **107 passed / 1,439 assertions**; dedicated Spoilage service suite: **9 passed / 62 assertions**. Python batch self-test and build passed. Known runtime image-reference and large-chunk build warnings remain.
- Saved Supplier operational backends: Flower, Inventory, Batch, Client Management, Order, Delivery/personnel access, Sales/Payments, Reports, User Management, Audit Trail and Dashboard. This is a tested checkpoint, not a claim that every planned integration, Client storefront, deployment or real-world ML validation is complete.
- Automatic Spoilage predictions load saved results and refresh changed inputs via browser-triggered POST, batched Python, fingerprints and shared cache locking. No manual Update All is required. Daily observation creation/scheduling is not provided by this refresh.
- Final browser acceptance of the new automatic flow, particularly an unchanged second refresh and changed-stock refresh, has not been explicitly reported with the suite/commit output. Ask for that result only if needed; do not repeat already passed tests without a new reason.

### Remaining work in priority order

| Priority | Work | Evidence and boundary |
|---|---|---|
| Complete (2026-11-17) | Capture actual storage condition | Approved Stock-In/Batch Edit dropdowns, validation, persistence, snapshots and audit tracking are implemented. Preserve unknown legacy storage; see the latest checkpoint above. |
| 2 | Live daily observations | Approved and saved: Stock-In drafts and transaction-bound ledger rebuilds for spoilage, releases and actual fulfillment; one row per batch/Philippine date. |
| 3 | Verify days on login/logout | Approved and saved: successful eligible Admin/Supplier authentication activity catches up past Philippine dates; no periodic schedule. Live drafts and valid completed-only prediction inputs remain. |
| Complete (2026-11-18) | Dashboard current-risk alerts | Approved current High/Critical forecasts, snapshot-aware notification counts and reference card layout; stale/unsupported forecasts excluded. See the latest checkpoint above. |
| 5 | Complete browser integration acceptance | Verify real MySQL/browser automatic refresh once, changed inputs and unavailable results, plus any still-unreported export/mobile acceptance. Service tests mock Python and do not establish all browser flows. |
| 6 | Client storefront phase | Starter client Blade files exist, but current routes have no Client portal group and AuthController's operational role allowlist excludes client. Supplier Client Management is complete separately; do not call the storefront functional. Confirm checkout/account/order ownership scope before that phase. |
| 7 | Real-data evaluation and deployment readiness | Synthetic presentation history cannot prove real-world accuracy. Verify the required ARIMA/RF/XGBoost comparison artifacts if still required by the thesis, and evaluate honestly on held-out data. Hosting, operational Python/cache/timeouts, backup/restore, security and final end-to-end acceptance remain release work. |

Recommended next implementation: **trustworthy completed-day observation collection**, delivered with full files and tests. Do not start another Supplier UI module or rebuild already completed backends.

### Documentation corrections and scope discipline

- See the [flower-level forecasting methodology](BUSINESS_LOGIC.md#flower-level-arima-forecasting) for training, live forecasting and held-out evaluation.
- Python communication is already local process/JSON; requirements.txt and .venv ignore rules are committed. Recreate venv on each device.
- Product scope already includes loose Stem and supplier-made finished Bouquet stock; no bouquet assembly/BOM deduction is approved.
- Exact-full single payment and fulfillment-only stock issue are already implemented/tested. Do not restore old partial-payment or Ready-for-Pickup deduction behavior from historical notes.
- Legacy requirements mentioning operational-user contact numbers or other fields should be reconciled with the owner-approved User backend before adding new columns; treat such discrepancies as review items, not automatic scope expansion.
- Keep physical adjustment/counting, production/BOM, public self-registration and GPS excluded/deferred unless Wyn explicitly changes scope.
- This review updates documentation only; it does not implement a collector, change application code or generate history.

## Audit Trail UI — owner-approved 2026-11-04

This is the current approval and next-task reference; earlier draft/pending-approval statements below are historical.

- Owner confirmed Audit Trail is done and approved its UI.
- Approved screen: read-only seeded activity records, compact search/Show Entries, native column sorting, pagination, table-only horizontal scrolling and activity detail modal. No manual Add/Edit/Delete or extra filter row.
- Search covers displayed actor name/User ID, module, action and affected record. Details show Audit ID, timestamp, actor/User ID, role snapshot, module/action/record, Success/Failed, source IP, description and previous/new values.
- Includes sample failed security-sensitive and unauthenticated events, alongside operational changes. Do not retain passwords, temporary passwords, credential hashes, tokens or secrets in actual logs.
- PDF, real Excel .xlsx and print export all matching rows across pages. Current exports contain the configured main event fields; previous/new values are available in the detail modal.
- Reuses existing Reports page/table CSS and export dependencies (`jspdf`, `jspdf-autotable`, `exceljs`). Audit-specific modal/detail CSS is separate.
- Changed files: `resources/views/supplier/audit-trail.blade.php`, `resources/css/supplier/audit-trail.css`, `resources/js/supplier/audit-trail.js`, app CSS/JS imports and `routes/web.php`. Keep `/supplier/audit-trail` / `supplier.audit-trail`; replace its placeholder mapping.
- Checks passed: syntax, unique sample IDs, failed/unauthenticated coverage, immutable sample records, export field coverage and no credential-valued sample fields. Owner accepted local UI; independent current production build, browser and export output checks were not verified here.
- Samples are read-only frontend examples; server-generated durable audit logging, Admin-only authorization and backend integration remain pending. UI approval does not establish those capabilities.
- Audit application commit/push is not yet verified. Current task: build/check and push Audit Trail, verify success, then review the full Supplier UI for consistency before choosing the next phase.
- All planned Supplier module UI screens have now been supplied and owner accepted the final Audit screen. This is a UI milestone only; do not declare the full application or backend complete. Separate Client storefront work remains deferred pending the Supplier review.


## User Management UI — owner-approved 2026-11-04

This is the current approval and next-task reference. Earlier module next-task entries are historical.

- Owner explicitly approved User Management UI after clarifying that its approval had not yet been recorded.
- Approved operations: Add/Edit User, View Details, Activate/Deactivate, temporary-password reset preview, fixed role permission reference and per-user session activity.
- Fixed roles: Admin, Supplier/Staff and Delivery Personnel. Account administration belongs to Admin; Supplier/Staff cannot access Reports, User Management or Audit Trail; Delivery Personnel operate assigned deliveries only.
- Enforce case-insensitive unique email, generated User IDs and valid role/status values. Prevent deactivation or demotion of the last active Admin, including edits through the form.
- New users and Admin password resets set the next-login password-change requirement in sample state. Dummy password inputs are cleared, never copied into records or activity history, and never displayed in details.
- Preserve approved Flower typography, compact Show Entries/search, native column sorting, pagination and table-only horizontal scrolling; no extra filter row.
- Changed files: `resources/views/supplier/users.blade.php`, `resources/css/supplier/users.css`, `resources/js/supplier/users.js`, app CSS/JS imports and `routes/web.php`. Keep `/supplier/users` / `supplier.users`; replace its placeholder.
- Checks passed: JavaScript syntax and isolated last-active-Admin deactivation/demotion safeguards, email uniqueness, fixed roles, generated ID and no stored-secret tests. Owner approved local UI; independent browser/current production-build checks were not verified.
- UI-only sample state resets on refresh. Password hashing, actual account creation/login, first-login enforcement, server permissions, session invalidation and durable audit events remain backend work.
- Application commit/push is not yet verified. Current task: build/check, stage, commit and push User Management, then confirm application push success.
- Audit Trail UI is now owner-approved (2026-11-04); see current milestone above. Its application push and full Supplier review remain pending.


## Mixed Stem / Bouquet Orders and Sales UI — owner-approved 2026-11-04

This is the current milestone and next-task reference. Earlier adaptation tasks are historical.

- Owner approved the mixed-item Order Management and Sales & Payments update.
- Order editor supports loose Stem and supplier-made finished Bouquet items in the same order; item selection and quantity/details labels show each unit.
- Snapshot item type, base unit and unit price on order lines; preserve existing price snapshots when editing. Stock availability/reservations and collection deductions are per item code; bouquet sales never consume component stems.
- Sales selling-price labels use per-unit wording. Completed sales preserve mixed line snapshots and include the applicable delivery fee.
- Top-selling quantities are grouped and ranked separately for Stem and Bouquet units, avoiding comparisons of incompatible quantities.
- Preserved one exact full payment per order, Pending verification/duplicate lock, manual confirmation and original payment/refund history.
- Preserved actual Pickup collection → Completed deduction once; Delivery completion coordination remains separate. No deduction at Ready for Pickup/Delivery.
- Changed files: `resources/js/supplier/orders.js`, `resources/views/supplier/orders.blade.php`, `resources/js/supplier/sales-payments.js`, `resources/views/supplier/sales-payments.blade.php`; existing CSS retained.
- Checks passed: syntax, mixed totals, unit snapshots, bouquet availability, per-item collection deduction, repeat protection, exact sample full payments and immutable Sales snapshots. Owner accepted local UI; independent browser and current local production build were not verified here.
- Catalog, Inventory, Batch, Order and Sales still use separate in-memory sample datasets. UI adaptation does not establish backend synchronization or persistence.
- Current task: build/check, stage, commit and push this mixed-item update, then verify application push success. No successful application push is claimed by this documentation update.
- Next module: Reports UI. Use unit-aware quantities, completed-order sales/refunds, actual spoilage events and distinguish physical stock from reservations. Keep approved typography; confirm any specialized report filters instead of automatically adding extra filter rows.


## Stem / Bouquet Inventory and Batch UI — owner-approved 2026-11-04

This is the current implementation milestone and next-task reference. Earlier module next-task entries are historical.

- Owner applied and approved the Inventory and Batch Stem/Bouquet update after the catalog update.
- Added separate supplier-made finished Bouquet sample items/batches alongside legacy Stem records. Item identity/options/details show the base unit; minimum-stock and movement/allocation labels use stems or bouquets as appropriate.
- Inventory summary displays Stem and Bouquet totals separately instead of combining incompatible quantities.
- Bouquet Stock-In accepts only finished Bouquet units with factor 1; reject Stem units or bouquet-to-stem conversions. Stem items retain their configured receiving conversions and historical batch conversion snapshots.
- Bouquet FIFO allocation and Stock-Out affect only the selected bouquet item's batches; no loose-stem deduction or production workflow.
- Unit configuration is unavailable for bouquets. Batch editing remains metadata-only and preserves quantities.
- Preserved confirmed pickup timing: Ready for Pickup is not Stock-Out eligible; collected Pickup Completed is eligible once. Delivery remains successful Delivered coordinated with linked-order Completed. No actual cross-module transaction is implemented in this prototype.
- Changed files: `resources/js/supplier/inventory.js`, `resources/views/supplier/inventory.blade.php`, `resources/js/supplier/batches.js`, `resources/views/supplier/batches.blade.php`. Existing CSS/visual design retained.
- Validation passed: JavaScript syntax, bouquet receiving, conversion rejection, FIFO splitting, loose-stem isolation, completed-pickup gate, repeated-issue prevention and metadata-only batch edit checks. Owner accepted local UI; independent browser/current local production build was not verified here.
- Inventory, Batch and catalog still use separate in-memory samples; reset on refresh. No database persistence or automatic module synchronization.
- Application commit/push for this update is not yet verified. Current task: build/check, stage, commit, push and confirm success.
- Mixed Stem/Bouquet Order and Sales UI is now owner-approved; verify its application push, then resume Reports UI. See current milestone above.


## Stem / Bouquet catalog UI — owner-approved 2026-11-04

This is an earlier catalog milestone; the Inventory/Batch approval above is the current next-task reference.

- Owner applied and approved the Flower Management catalog update supporting supplier-made ready-made bouquets alongside loose stems.
- Added Item Type (Stem / Bouquet) in Add, table and details; automatic read-only Base Unit; unit-aware minimum-stock labels; two sample bouquet records.
- Existing catalog samples default to Stem. Existing item type is locked in Edit to preserve stock-unit meaning. Existing FLW codes and navigation are retained; no module rename.
- Preserved approved typography, compact Show Entries/search, native sorting, balanced table columns, details, image handling and actions. No additional filters.
- Changed files: `resources/views/supplier/flowers.blade.php`, `resources/css/supplier/flowers.css`, `resources/js/supplier/flowers.js`.
- Validation: JavaScript syntax and isolated legacy-default, bouquet creation, derived-unit, type-lock editing and detail/unit-label checks passed; owner approved local UI. No independent browser run or local production build was verified here.
- Catalog changes remain in-memory UI samples. Inventory, Batch, Orders and Sales still require type/unit adaptation and do not automatically consume this catalog.
- Current task: build/check, commit and push this approved catalog update and verify application push success. Application push is not yet verified.
- Next implementation: Inventory and Batch Stem/Bouquet support, followed by dependent Order/Sales unit handling before Reports. Keep one-full-payment policy and actual collection/Completed fulfillment Stock-Out rules.


## Stems and supplier-made bouquets — confirmed 2026-11-04

This current scope supersedes earlier stem-only catalog/order assumptions.

- The shop sells both loose flower stems and pre-made bouquets received already assembled from the supplier.
- Treat stems and finished bouquets as distinct stock items with their own product code, information, minimum-stock threshold, selling price and receiving batch records.
- Base stock/sales units: Stem for loose flowers; Bouquet for ready-made bouquets. Receiving conversions must remain within the same item's base unit; never infer a bouquet-to-stems conversion.
- Receive supplier-made bouquets directly through Stock-In as finished Bouquet units. No shop production, assembly recipe/BOM or loose-stem deduction is required for these receipts.
- Example: receiving 10 bouquets increases finished bouquet stock by 10; loose stem stock is unchanged.
- Orders may mix items, e.g. 5 stems and 1 bouquet. Snapshot each item's type/unit/price, calculate totals per unit and reserve quantities from each item's own stock.
- Confirmation reserves stock; Ready for Pickup, Ready for Delivery and Out for Delivery do not deduct physical inventory.
- Actual collection confirmed as Pickup Completed, or successful Delivered coordinated with the linked order becoming Completed, triggers the order-linked Inventory Stock-Out once. FIFO reduces the corresponding Stem or Bouquet batch quantities and consumes reservations in the same backend transaction.
- Selling a bouquet deducts finished Bouquet units only; never deduct its component stems again.
- Keep the confirmed one-exact-full-payment rule. Payment itself does not deduct stock.
- Required implementation scope: catalog item type/unit, Inventory receiving/reservation/Stock-Out, Batch units, mixed Order lines, Sales price labels/snapshots and Reports unit-aware quantities. Preserve the approved visual design and compact table controls.
- Catalog, Inventory and Batch Stem/Bouquet UI are now owner-approved (2026-11-04); Order and Sales adaptations remain pending. See the current milestone above.
- Next task: verify catalog application push, then adapt Inventory/Batch and dependent modules before Reports. Keep naming/navigation changes for separate review; no automatic module rename is implied.


## Pickup Stock-Out timing — owner decision 2026-11-04

This decision supersedes all earlier Ready for Pickup Stock-Out instructions.

- Confirmed reserves the full order quantity without reducing Inventory On-Hand or Batch Remaining.
- Ready for Pickup means prepared and awaiting collection. Keep the reservation active; do not create Stock-Out or deduct batch quantities.
- When staff confirms the customer actually collected the order and marks the Pickup order Completed, Inventory performs Stock-Out using FIFO batch allocation. Reduce On-Hand and Batch Remaining and consume the reservation in the same transaction, exactly once.
- Repeated completion requests must not deduct twice. Keep an order-linked movement and enforce transactional/idempotent fulfillment processing in the backend.
- Delivery timing remains successful Delivered; payment confirmation alone never deducts stock.
- Cancellation before actual pickup releases the reservation without a stock restoration because no pickup Stock-Out has occurred.
- Documentation updated only for this decision. Existing Order/Inventory prototype code still needs its trigger, active reservation states, confirmation text and sample data changed from Ready for Pickup to actual collection/Completed. No application change/build/push is claimed here.


## Payment policy — single full payment (2026-11-04)

This owner decision supersedes all earlier partial/installment/multiple-payment requirements and UI descriptions below.

- Each order accepts one payment for exactly its entire order total, including any delivery fee. Partial payments, installments, split payments and second collections are prohibited.
- Record Payment lists only non-cancelled orders with no existing payment record and no recorded refund. A pending full payment also removes the order from the dropdown.
- Amount is auto-filled/read-only. Validate exact equality again on record and confirmation; reject underpayment, overpayment and duplicate order payments. Future backend must enforce the same rule transactionally with an order-level uniqueness constraint.
- Recording remains Pending verification; Pending is a transaction state, not paid status. After Admin verifies the whole payment, the order becomes Paid. Unpaid orders may exist awaiting payment; remove Partially Paid from order status options/samples.
- Preserve Cash, Bank Transfer, E-wallet and required online references. Refunds retain their original payment/history, remain capped by the refundable confirmed amount and do not allow another collection in this prototype.
- Payment timing relative to fulfillment is not newly decided by this rule; this change does not add an unapproved payment gate to Order/Delivery transitions.
- Updated prototype logic prepared for `resources/js/supplier/sales-payments.js` and the partial sample in `resources/js/supplier/orders.js`. Isolated checks passed for exact totals, partial rejection, pending lock, duplicates and confirmation. Local build/browser verification remains pending.
- Application repository write was blocked by GitHub integration HTTP 403; application changes have not been pushed. Apply the supplied local changes and build/push separately. Documentation commits are independent.
- Current task: apply and verify the single-full-payment change, then proceed to Reports UI. Backend/database integration remains deferred.


## Sales & Payments UI — owner-approved 2026-11-04

This is the current milestone and next-task reference; earlier module milestones are historical.

- Owner approved Selling Prices, Sales Records and Payments tabs, financial details/history, summary cards, top-flower quantities and sample sales trend.
- Keep Flower typography, compact Show Entries/search, native column sorting, pagination and table-only horizontal scrolling. No extra filter row.
- Selling prices are per stem. Changes apply to future orders; existing order/Sales item price snapshots are preserved. Amounts use integer centavos and positive two-decimal input validation.
- One sample Sales Record is generated per Completed sample order; payment receipt alone does not create a sale. Cancelled orders are excluded. Sales Records are read-only.
- Record Payment's Order dropdown uses this module's separate sample orders, not live Order Management records. Eligible orders are not Cancelled, have no recorded refund and have a positive balance after confirmed and pending payment amounts. Pending, Confirmed, Processing and Completed orders may appear when eligible.
- Cash, Bank Transfer and E-wallet are supported; online methods require a reference. Recording creates Pending; Admin confirmation requires verification remarks. Pending amounts do not count as confirmed payments or sales, but reserve the unrecorded collection allowance to prevent duplicate over-recording.
- Reject overpayments and repeated references for the same online method in this prototype. Recheck eligibility/balance before confirmation. Preserve automatic IDs/date/time and payment history.
- Admin-approved sample refunds require an amount and reason, cannot exceed the remaining refundable amount of the linked confirmed payment, and retain the original payment. No actual money transfer occurs.
- Refunded order status and financial breakdown show confirmed payments, refunds, net collected, pending payments and outstanding before refunds. Further collection is blocked on refunded sample orders pending the detailed adjustment workflow.
- Prototype reporting: refunds reduce the original completed sale/date bucket; top flowers show completed quantities before refund adjustment. Final report-period/refund treatment remains for Reports design. PDF/Excel exports are not implemented here.
- All prices/orders/payments/refunds/history are in-memory samples and reset on refresh. No actual Orders sync, payment gateway, bank verification, database or server authorization.
- Application areas: `resources/views/supplier/sales-payments.blade.php`, `resources/css/supplier/sales-payments.css`, `resources/js/supplier/sales-payments.js`, app CSS/JS imports and `routes/web.php`. Keep `/supplier/sales-payments` / `supplier.sales-payments` and replace its placeholder.
- Troubleshooting: supplied log identified `View [supplier.sales-payments] not found`; ensure the Blade file exists at the exact path above, then clear compiled views. Owner subsequently reviewed and approved the UI.
- Validation: owner accepted local UI. No independent current production build, browser run or Sales & Payments application commit/push has been verified.
- Current task: build/check, stage, commit and push Sales & Payments; verify application push. Next module: Reports UI. Separate Client storefront and backend/database work remain deferred.


## Delivery Management UI — owner-approved 2026-11-04

This is an earlier milestone; the Sales & Payments milestone above is the current next-task reference.

- Owner approved Delivery Management UI. Preserve Flower Management typography, compact Show Entries/search, native column sorting, pagination and table-only horizontal scrolling; no extra filter row.
- Approved operations: View Details, Schedule/Reschedule with remarks, Assign/Reassign active authorized delivery personnel, Dispatch, Delivered with proof, Failed attempt with reason, Cancel Delivery and timestamped actor/status history.
- No Add Delivery button: future backend integration creates one linked delivery record when a Delivery order reaches Ready for Delivery. Pickup orders do not create deliveries.
- Dispatch requires a Ready for Delivery linked order, schedule and active assigned personnel. Dispatch changes sample delivery/order to Out for Delivery without Stock-Out.
- Delivered requires recipient name, delivery remarks and a readable JPEG/PNG/WebP photo up to 5 MB. Completion time is automatic. The prototype changes its local linked-order status to Completed and marks the sample fulfillment trigger once; no actual Inventory/FIFO deduction or Sales record is created.
- Proof uses a browser-session object URL only: no upload or persistent storage. Data and images reset on refresh.
- Failed attempts remain in history and do not cancel the order. Reschedule before redispatch; reassignment alone does not clear Failed. No fixed attempt cap.
- Cancellation requires a reason, preserves history and does not cancel the linked order or release its reservation. Prototype cancellation is available before dispatch; Out for Delivery exposes Delivered/Failed operations.
- Delivered and Cancelled are terminal/read-only in this prototype. Revision and busy checks guard repeated updates.
- Standalone sample delivery/personnel/order states are not synchronized with the existing Order module. Actual permissions, delivery creation, durable proof uploads, Inventory Stock-Out and order completion coordination remain backend work.
- Files: `resources/views/supplier/deliveries.blade.php`, `resources/css/supplier/deliveries.css`, `resources/js/supplier/deliveries.js`, app CSS/JS imports and `routes/web.php`. Keep `/supplier/deliveries` and `supplier.deliveries`; remove its placeholder mapping.
- Validation: owner approved the local UI. Independent current build/browser checks and Delivery application commit/push have not been verified.
- Current task: build/check, stage, commit and push Delivery Management; verify push success. Next module: Sales & Payments UI. Separate Client storefront and backend/database work remain deferred.


## Order Management UI — owner-approved 2026-11-03

This is an earlier UI milestone; the Delivery Management milestone above is the current next-task reference.

- Owner accepted the supplied Order Management UI after clarification of approval and completion flows.
- Approved screen: Add/Edit orders before Processing, multiple flower items, generated Order ID, registered client selection, Delivery/Pickup, required delivery address, optional notes, price snapshots, calculated subtotal/fee/total, view details, status history and cancellation with a reason.
- Reuse Flower typography, Show Entries, compact search, native column sorting, pagination and table-only horizontal scrolling. No extra filter row.
- Approval is in Order Management: Pending → Confirmed via the next-status arrow and Mark Confirmed. Confirmation checks full sample availability and reserves stock without reducing physical on-hand.
- Pickup flow: Pending → Confirmed → Processing → Ready for Pickup → Completed. Ready for Pickup keeps stock reserved; actual collection confirmed as Completed triggers Inventory Stock-Out once.
- Delivery flow: Pending → Confirmed → Processing → Ready for Delivery → Out for Delivery → Completed. This prototype stops at Ready for Delivery; Delivery Management will own dispatch and Delivered proof. Future successful Delivered coordinates Inventory Stock-Out and Order completion.
- Order Status and Payment Status are separate. Payments are read-only samples; Sales & Payments owns transactions and refunds.
- Reject insufficient full sample allocation; aggregate repeated flower quantities. No partial fulfillment or pending-stock queue. Pending orders do not reserve stock.
- Preserve cancellation reasons/history; release active reservations on cancellation. Completed orders cannot be cancelled. Already-stocked-out orders are blocked from cancellation in this prototype until future Inventory correction integration.
- Prototype boundaries: separate in-memory sample clients, flowers, aggregate stock and orders; reset on refresh. No actual Inventory/FIFO, Delivery record, payment, Sales record, database, authorization or cross-module synchronization.
- Sample fixed delivery fee is PHP 150 for UI review only; actual system configuration remains undecided. Editing an order with sample payments blocks total changes until future financial adjustment integration.
- Files: `resources/views/supplier/orders.blade.php`, `resources/css/supplier/orders.css`, `resources/js/supplier/orders.js`, app CSS/JS imports and `routes/web.php`. Keep `/supplier/orders` and `supplier.orders`; replace the orders placeholder mapping.
- Validation: owner approved local UI; independent production build, browser execution and Order application commit/push have not been verified.
- Current task: build/check, stage, commit and push Order Management; verify push. Next module: Delivery Management UI. Separate Client storefront and backend/database work remain deferred.


## Client Management UI — owner-approved 2026-11-03

- Owner approved Supplier Client Management after removing Account Status, Registered From/To and Reset filters.
- Approved UI: Add/Edit Client, view profile, Activate/Deactivate confirmation, sample order history and derived purchase summary.
- Keep Show Entries, compact Client ID/name/email search, native column sorting, pagination and table-only horizontal scrolling. Reuse Flower typography and controls; do not reintroduce filter rows automatically.
- Required name/email/contact/address, generated Client ID, automatic registration date and Active/Inactive status. Prototype email uniqueness is case-insensitive.
- Temporary password input is creation-only and preview-only; it is cleared and never copied into client records or persisted. Actual password hashing, first-login password change, authentication, authorization and inactive-account enforcement remain backend work.
- All client changes use in-memory sample data and reset on refresh. Sample order history is read-only. Completed Purchases sums completed sample order amounts; it is not a payment balance or final financial integration.
- Application areas: `resources/views/supplier/clients.blade.php`, `resources/css/supplier/clients.css`, `resources/js/supplier/clients.js`, app CSS/JS imports and `routes/web.php`. Keep route `supplier.clients` at `/supplier/clients`; remove its placeholder mapping.
- Validation: owner accepted the local UI. No independent current production build, browser execution or Client application commit/push has been verified.
- Next task: build/check and push Client Management, verify the application push, then begin Order Management UI. The separate Client storefront panel remains deferred.


## Client Management controls — owner decision 2026-11-03

- Remove Account Status, Registered From, Registered To and Reset controls from Client Management.
- Keep Show Entries, compact search by Client ID/name/email, native DataTables column sorting and pagination.
- Remove obsolete Blade markup, CSS selectors, JavaScript event bindings and date/status filtering logic together. Never reference removed element IDs.
- For upcoming Supplier module UI drafts, use this compact toolbar by default. Do not add extra filter rows automatically; ask for module-specific confirmation before introducing them. Previously documented Reports/Audit and other specialized filter requirements remain recorded for review when those modules are built.
- This decision supersedes the earlier Client status/registration-date filter requirement. Client account status and registration date remain record/profile fields; status editing and activation/deactivation remain available.
- Client Management UI is now owner-approved after filter removal. Its application build and push remain unverified.
## Spoilage Prediction UI — owner-approved 2026-11-03

- Owner approved the screen after typography was matched to Flower Management.
- Four summary cards: monitored batches, Low, Medium and combined High/Critical risk.
- Card-contained heading, compact Show Entries/search, native DataTables column sorting (risk severity order), pagination and table-only horizontal scrolling.
- View-only assessment modal shows batch/flower information, remaining stems, receiving/harvest/optional freshness dates, sample assessment date, indicators and recommended actions.
- Typography reference: title 25px, description 13px, table headers 11px, body/name 12px, code and risk badges 10px, search/select 12px, results info 11px and pagination 12px. Controls are 40px high; desktop action buttons 32px; modal title 19px.
- Fixed sample assessment date: 2026-11-03. Risk levels are explicit sample values, not computed predictions. No trained ML model, confidence score or accuracy claim.
- No stock deduction or batch-status mutation. Confirmed spoilage remains an Inventory Stock-Out with required remarks; a passed freshness date does not establish spoilage.
- Files: `resources/views/supplier/spoilage-prediction.blade.php`, `resources/css/supplier/spoilage-prediction.css`, `resources/js/supplier/spoilage-prediction.js`; CSS/JS imports in `resources/css/app.css` and `resources/js/app.js`.
- Replace the spoilage placeholder with an explicit view route, keeping `/supplier/spoilage-prediction` and `supplier.spoilage-prediction`.
- Validation: owner approved the local appearance. No independent browser run, current production build or application commit/push was verified for this module.
- Next exact task: build/check, commit and push Spoilage Prediction UI, verify push, then begin Supplier Client Management UI. The separate Client panel remains deferred.
## A. Supplier / Admin Panel

The project owner supplied the following module order. This is also the initial Supplier/Admin UI implementation order after the shared UI foundation.

| UI order | Module | Purpose |
|---:|---|---|
| 1 | Dashboard | Overall business overview |
| 2 | Flower Management | Manage flower information |
| 3 | Inventory Management | Monitor stocks and movements |
| 4 | Batch Management | Track individual flower batches |
| 5 | Spoilage Prediction | Predict which flower batches are at risk of spoilage |
| 6 | Client Management | Manage customers |
| 7 | Order Management | Manage client orders |
| 8 | Delivery Management | Manage deliveries |
| 9 | Sales and Payment Management | Manage sales and payments |
| 10 | Reports | Generate business reports |
| 11 | User and Access Management | Manage accounts and permissions |
| 12 | Audit Trail | Track system activities |

### Supplier/Admin UI notes

- **2026-11-03:** Flower Management UI is owner-approved and is the visual reference for the next Supplier modules. Inventory, Batch Management and Spoilage Prediction UI are also approved; Supplier Client Management UI is next after the Spoilage application push is verified. Reuse styling while preserving each module's own business workflow.

- Management-oriented layout.
- Desktop-first and responsive.
- Bootstrap components, custom CSS, and Flexbox as appropriate.
#### Flower Management — approved scope (2026-11-02)

**Purpose:** Maintain the flower records used by inventory and the Client catalog.

**Fields**
- Flower Code — automatically generated.
- Flower Name — required.
- Category — required.
- Description — required.
- Primary Flower Image — optional; one primary image per flower.
- Minimum Stock Threshold — required, positive integer; used by Inventory Management for low-stock monitoring.
- Status — Active or Inactive.

**Actions and controls**
- Add, view, and edit flower records.
- Deactivate a flower instead of permanently deleting it when related records exist.
- Search by flower name or flower code.
- Approved UI (2026-11-03): Show Entries and compact search toolbar, native DataTables header sorting, and bottom pagination; category/status toolbar filters and a separate Sort dropdown are removed.

**Confirmed rules**
- A flower can be saved without an image, but not without its name, category, or description.
- Inventory unit/conversion belongs to Inventory Management. The minimum stock threshold is configured per flower in Flower Management. Selling prices are owned by Sales and Payment Management, not Flower Management.

#### Inventory Management — approved scope (2026-11-02)

**UI status — 2026-11-03:** Owner-approved local frontend prototype. Includes overview, Inventory List/History, Stock-In/Out, FIFO allocation preview, batch details, Stock-In editing and unit configuration. Follow the Flower Management design reference. Backend persistence and application push are tracked separately.

**Purpose:** Monitor consolidated flower stock, receive and issue stock, track batches, and review every stock movement.

**Inventory overview**
- Show total available inventory and per-flower quantities.
- Show stock status: Normal, Low Stock, or Out of Stock.
- Show Low Stock alerts using each flower's fixed minimum stock threshold, configured in Flower Management.

**Stock-In**
- Record incoming stock.
- Every Stock-In automatically creates a corresponding Batch Record with a unique Batch Number.
- Allow entry using the flower's configured inventory unit (for example, Bunch, Bundle, or Box).
- Convert entered quantities to the standard base unit, Stem, for inventory computation.
- Include a Remarks field/column for every Stock-In movement.
- Allow editing of Stock-In records.

**Stock-Out**
- Record outgoing stock manually, including customer-order stock and spoiled flowers.
- Include a Remarks field/column for every Stock-Out movement.
- Use FIFO by default: allocate from the oldest available batch first.
- Automatically split a Stock-Out across multiple batches when the requested quantity exceeds the remaining quantity in the oldest batch.
- Allow authorized users to override FIFO and select another batch; record the reason in Remarks.
- Block the transaction when available stock is insufficient. Negative inventory is not allowed.

**Batch-based inventory and units**
- Consolidated available quantity is derived from batch quantities; do not maintain a separate independent stock quantity.
- Each flower has a configurable inventory unit and conversion to the standard base unit, Stem (for example, 1 Bunch = 10 Stems).
- Every Stock-In creates its own batch.
- Support partial batch consumption; a batch remains available with its remaining quantity until depleted.
- Retain batch records after depletion for history and traceability.

**Inventory History**
- Record every Stock-In and Stock-Out movement.
- Show date/time, flower, affected batch, movement type, quantity, Remarks, and the user who performed the movement.
- Preserve the history of batch allocations, including FIFO allocation or an authorized manual override.

**Stock correction**
- The owner specified that a correction should be handled by editing the Stock-In record and its Remarks; no separate reversal-transaction workflow is included in the approved scope.

**Deferred**
- Stock Adjustment / Physical Inventory Counting is explicitly excluded for now.

#### Batch Management — approved scope (updated 2026-11-03)

**UI status:** Owner-approved. Keep View/Edit actions, compact Show Entries/search and native sorting. Remove the filter row and separate Mark as Spoiled action; scroll only the table, with results/pagination outside the scroll area.

**Purpose:** Manage individual flower batches created by Stock-In, including batch details, status, freshness monitoring, and traceability. Inventory Management remains responsible for stock movement transactions and quantity calculations.

**Batch information**
- Batch Number — automatically generated and unique.
- Flower — linked automatically from the Stock-In that created the batch.
- Date Received — recorded automatically from Stock-In.
- Initial Quantity — captured from Stock-In and normalized to the standard base unit, Stem.
- Remaining Quantity — maintained through Inventory Management Stock-Out allocations; not directly editable in Batch Management.
- Harvest Date — required.
- Expected Freshness / Expiry Date — optional.
- Remarks — optional batch notes.
- Supplier / Source is not recorded; the owner confirmed that the flowers are sourced directly by the business, so no Supplier/Source column is needed.

**Batch status**
- Available — remaining quantity equals the initial quantity and the batch is usable.
- Partially Used — remaining quantity is greater than zero but lower than the initial quantity.
- Depleted — remaining quantity is zero due to stock consumption.
- Spoiled — set by the backend Inventory spoilage Stock-Out that consumes the batch's remaining quantity; no separate Batch marking action.

**Actions and controls**
- View batches and complete Batch Details.
- Search by Batch Number or Flower Name.
- Flower/Status/Date Received filter controls are removed from the approved Batch UI (2026-11-03).
- View batch-specific Stock-In and Stock-Out history.
- Edit batch metadata only; quantities and inventory movements cannot be edited directly from Batch Management.
- View the Spoiled status produced by Inventory; required spoilage remarks are recorded on the Inventory Stock-Out.
- Retain depleted and spoiled batch records for traceability; do not permanently delete batches with inventory history.

**Confirmed rules**
- Every Stock-In automatically creates one Batch Record with a unique Batch Number.
- Remaining Quantity is updated through Inventory Management transactions and batch allocations.
- FIFO remains the default Stock-Out allocation method; authorized FIFO overrides follow the Inventory Management rules.
- Inventory records the spoiled quantity as a Stock-Out with a required reason/remark. If it consumes the batch's remaining quantity, the same backend transaction sets the batch to Spoiled. Partial spoilage leaves the usable remainder; Batch Management does not perform a second deduction.
- Expiry/freshness dates generate warnings as the date approaches; warnings do not automatically deduct stock or mark a batch as Spoiled.
- Spoilage Prediction does not automatically change batch status or deduct stock.

#### Spoilage Prediction — approved scope (2026-11-02)

**Purpose:** Use a Machine Learning (ML) model to estimate spoilage risk for flower batches and help the owner prioritize attention. Predictions are advisory only.

**Prediction inputs**
- Model input is the daily spoiled quantity divided by daily opening quantity, pooled by flower and date.
- Expected Freshness / Expiry Date is optional; the prediction workflow must handle batches where it is not provided, using only supported available inputs.
- Relevant batch context may include Flower, Date Received, and Remaining Quantity when supported by the trained model and available data.
- See the [flower-level forecasting methodology](BUSINESS_LOGIC.md#flower-level-arima-forecasting) for training, live forecasting and held-out evaluation.

**Risk levels**
- Low — low predicted spoilage risk.
- Medium — increasing spoilage concern.
- High — high predicted spoilage risk.
- Critical — very high predicted risk requiring prompt attention.
- Apply configured cumulative fraction thresholds of 10%, 25% and 50% for Medium, High and Critical.

**Dashboard and prediction page**
- Show spoilage-risk summaries and at-risk batch counts on the Supplier/Admin Dashboard.
- Provide a dedicated Spoilage Prediction page with batch risk list, search by Batch Number or Flower Name, filters by risk level and flower, and prediction details.
- Show the prediction basis/reason where the model can provide a reliable explanation.
- Provide recommendations to prioritize high-risk batches for Stock-Out.

**Advisory-only rules**
- Predictions and recommendations do not automatically change batch status, deduct inventory, change FIFO allocation, or create Stock-Out transactions.
- Actual spoilage remains a manual process under Batch Management and Inventory Management.
- Only batches with remaining usable inventory are included in active risk monitoring.
- Spoiled/depleted batches remain in records for traceability but are not active prediction targets.

**Spoilage Event Records for ML training**
- Record actual spoilage outcomes and link each event to the relevant Flower and Batch.
- Capture Spoilage Date, Spoiled Quantity, and Spoilage Reason.
- Train on completed daily observations, including verified zero-spoilage days.
- Do not claim prediction accuracy until a model has been trained, tested, and validated using sufficiently representative data.
- Historical risk-assessment snapshots and manual condition-observation scoring are not included in the initial scope.

#### Order Management — approved scope (2026-11-02)

**Purpose:** Manage client orders from submission through fulfillment, coordinate inventory reservation and stock movement, and display payment status while Sales and Payment Management owns payment transactions.

**Order information**
- Order ID — automatically generated and unique.
- Client — linked to a registered client account.
- Order Date — recorded automatically.
- Each order must contain at least one item; every item links to a Flower and requires a quantity greater than zero.
- Unit Price comes from Sales and Payment Management and is saved as a snapshot on each order item. Later price changes must not alter existing orders.
- Item Subtotal and Order Total are calculated automatically.
- Delivery Address is required for Delivery, not Customer Pickup. Order Notes are optional.
- Order Status and Payment Status are tracked separately.

**Order sources and confirmation**
- Orders may be submitted through the Client Panel or created manually by Supplier/Admin.
- Admin manually reviews and confirms submitted orders.
- Inactive clients cannot place new orders, consistent with Client Management rules.

**Order statuses**
- Pending — submitted and awaiting Admin review.
- Confirmed — reviewed and accepted by Admin.
- Processing — preparation is underway.
- Ready for Delivery or Ready for Pickup — preparation is complete and the order is awaiting handover.
- Out for Delivery — handed to the delivery process; applies to Delivery only.
- Completed — delivered to the client or collected through Customer Pickup.
- Cancelled — terminal status; retain the order and cancellation reason for history and audit.

**Payment status display**
- Track Unpaid, Paid, and Refunded separately from Order Status.
- Order Management displays payment status and summary only.
- Sales and Payment Management owns payment recording and transaction operations.

**Inventory coordination**
- Check available-to-allocate inventory before confirmation, subtracting quantities already reserved by other confirmed orders. Reject an order if the full quantity is unavailable; do not create a pending-stock queue or allow overselling.
- Reserve required inventory when the order becomes Confirmed. Reservation does not reduce physical on-hand stock and is not an actual Stock-Out.
- Record actual customer-order Stock-Out through Inventory Management at the fulfillment-specific trigger: Delivery orders are stocked out when successfully marked Delivered; Customer Pickup orders are stocked out only when actual collection is confirmed and the order is marked Completed.
- Apply Inventory Management batch allocation and FIFO rules to actual Stock-Out, coordinating reservation and deduction to prevent double-counting.
- Partial fulfillment is not allowed in the initial scope.
- Cancellation releases any active reservation. If Stock-Out has already occurred, inventory must be corrected/restored through Inventory Management before cancellation is finalized.
- Negative inventory is prohibited.

**Editing and cancellation**
- Clients may edit their own Pending orders.
- Supplier/Admin may edit an order before it reaches Processing.
- Clients may cancel Pending orders.
- Supplier/Admin may cancel later non-completed orders with a required cancellation reason.
- Completed orders cannot be cancelled.
- Preserve cancelled orders and status history; record each status change with date/time and responsible user.

**Fulfillment**
- Support Delivery and Customer Pickup.
- Delivery orders require a delivery address. Delivery Management owns delivery assignment and delivery-specific tracking.
- Customer Pickup skips Out for Delivery.
- Order Management displays fulfillment progress; Delivery Management owns delivery operations.

**Still to resolve before implementation**
- No pending-stock queue is included. Reject a new order when available-to-allocate stock, after existing reservations, is insufficient for full fulfillment.
#### Delivery Management — approved scope (2026-11-02)

**Purpose:** Coordinate and monitor deliveries for orders using the Delivery fulfillment method. Customer Pickup is not managed as a delivery.

**Delivery information**
- Delivery ID — automatically generated and unique.
- Order ID — linked to one Delivery order.
- Client Name and Contact Number — sourced from the related order/client record.
- Delivery Address — required and retained as a snapshot for the delivery.
- Assigned Delivery Personnel — selected from active, authorized delivery personnel.
- Scheduled Delivery Date and Time — set by Admin.
- Delivery Status — tracked separately from Order Status.
- Delivery Notes — optional.
- Proof of Delivery — recipient name, delivery remarks, and photo proof.

**Core features**
- View all delivery records and complete delivery details.
- Search by Delivery ID, Order ID, or Client Name.
- Filter by Delivery Status and scheduled date.
- Assign and reassign delivery personnel; retain assignment history.
- Schedule and reschedule deliveries.
- Update delivery status and record failed attempts with reasons.
- Record Proof of Delivery and view delivery history per order.
- Coordinate delivery progress with Order Management.

**Delivery statuses**
- Pending — delivery record exists but is not yet scheduled/assigned.
- Scheduled — delivery date and time have been set.
- Assigned — delivery personnel has been assigned.
- Out for Delivery — order has been dispatched.
- Delivered — successfully received by the client/recipient.
- Failed — a delivery attempt was unsuccessful.
- Rescheduled — the delivery schedule has been changed.
- Cancelled — delivery operation has been cancelled.

**Confirmed workflow and business rules**
- A delivery record is automatically created when a Delivery order reaches Ready for Delivery.
- Only Delivery orders may have delivery records; Customer Pickup does not create a delivery.
- Admin/Supplier and dedicated Delivery Personnel accounts may participate in delivery operations. Admin manually assigns or reassigns active, authorized delivery personnel.
- Admin sets the delivery date and time.
- An order must be Ready for Delivery before it can be dispatched / marked Out for Delivery.
- Reassignment and status changes retain their history, including date/time and responsible user.
- Marking a delivery Delivered requires recipient name, delivery remarks, and photo proof, plus the delivery completion date/time.
- Marking a delivery Failed requires a failure reason. Failed attempts remain in history and do not automatically cancel the order.
- Admin handles rescheduling and reassignment after a failed attempt.
- No fixed attempt limit is imposed initially; further attempts are subject to Admin decision.
- Delivery status remains separate from Order Status. A successfully delivered order is eligible to move to Completed in Order Management; delivery status updates must be coordinated with that module.
- Delivery tracking uses status updates only; live GPS tracking and continuous location tracking are excluded from the initial scope.

**Confirmed decisions**
- Apply a fixed delivery fee configured in system settings to eligible Delivery orders; the actual fee amount and detailed configuration controls will be specified during detailed design.
- Clients can view delivery status and scheduled delivery information in the Client Panel. Do not expose personal contact details of delivery personnel.

**Not implemented**
- This is a requirements/documentation milestone only. No Delivery Management UI, backend, database schema, GPS integration, or delivery transaction code has been implemented.


#### Sales and Payment Management — approved scope (2026-11-02)

**Purpose:** Manage flower selling prices, recognize completed orders as sales, record payment transactions, track balances/refunds, and provide sales/payment summaries and reports.

**Selling price and sales records**
- Supplier/Admin manually sets the selling price for each flower in Sales and Payment Management.
- A price change applies to new orders only. Existing orders retain the unit-price snapshot saved on each order item.
- Automatically create one Sales Record when an order becomes Completed.
- Generate a unique Sales ID and link the record to its Order ID and client.
- Preserve the completed order's flower items, quantities, unit-price snapshots, subtotals, order total, and applicable fixed delivery fee.
- Retain historical sales records; do not create duplicate sales records for the same order.
- Dashboard metrics: Total Sales, Number of Sales Transactions, Sales Today, Sales This Month, Top Selling Flowers, and Sales Trend Chart.
- Support viewing, searching, and filtering sales transactions, plus sales reports.

**Payment records and transactions**
- Generate a unique Payment ID for each payment transaction and link it to the related Order ID; obtain client details from the order.
- Record payment date/time automatically, payment method, amount paid, payment status, and applicable reference number.
- Supported payment methods: Cash, Bank Transfer, and E-wallet.
- Require a Reference Number for applicable online payments (Bank Transfer and E-wallet).
- Admin manually verifies and confirms online payments. Cash payments are also recorded and confirmed by Admin.
- Require one full payment exactly equal to the order total; installments and additional payment transactions are prohibited.
- Track payment statuses: Unpaid, Paid, and Refunded.
- Show payment history, total amount paid, and outstanding balance per order.
- Admin records and approves refunds; retain the original payment and refund history.
- Support searching/filtering payment records and payment summaries.

**Reports and exports**
- Provide daily, weekly, monthly, and yearly sales summaries.
- Support PDF and Excel export for reports.

**Confirmed business rules**
- Sales are recognized when the related order reaches Completed, not merely when payment is received.
- Sales reporting is based on completed orders and subtracts recorded refunds. Partial payments must not be counted as additional sales.
- Payment transactions are separate from Sales Records.
- Payment Status is Unpaid until a confirmed payment is recorded; Paid only when the single confirmed payment exactly matches the required total; Refunded when a refund is recorded according to the refund workflow.
- Order Management displays payment status and summary; Sales and Payment Management owns price setting, Sales Records, payment transactions, and refunds.
- Cancelled orders are not recognized as completed sales.
- Delivery fees are included in the order total when applicable, using the fixed fee configured in system settings.

**Not implemented**
- This is a requirements/documentation milestone only. No Sales and Payment Management UI, backend, database schema, payment gateway integration, or report generator has been implemented.



#### Reports — approved scope (2026-11-02)

**Purpose:** Provide Supplier/Admin with a centralized, read-only view of business performance and operational activity using records owned by the relevant modules.

**Report categories**
- **Sales Reports:** gross sales, refunds, net sales, sales by date/period, top-selling flowers, and sales trends.
- **Payment Reports:** confirmed payments, unpaid/outstanding balances, payment methods, and refund totals/history.
- **Inventory Reports:** current stock by flower, Normal/Low Stock/Out of Stock status, Stock-In/Stock-Out history, and batch quantities/remaining stock.
- **Order Reports:** order counts, order status breakdown, Delivery versus Customer Pickup, and cancelled orders.
- **Delivery Reports:** delivered and failed deliveries, rescheduled deliveries, delivery performance, and delivery volume by period.
- **Client Reports:** registered clients, Active/Inactive counts, top clients by completed purchases, and client order activity.
- **Spoilage Reports:** actual spoiled quantities, spoilage events by flower and batch, and spoilage trends.

**Filters and presentation**
- Support Daily, Weekly, Monthly, Yearly, and Custom Date Range filters.
- Provide category-appropriate search and filters.
- Present suitable summary cards, charts, and detailed tables.
- Provide a printable report layout.

**Export and access**
- Support PDF export, Excel export, and direct printing.
- Reports access is restricted to Supplier/Admin users.

**Confirmed business rules**
- Reports are read-only and use the source records maintained by their respective modules; Reports does not create or modify operational transactions.
- Sales figures follow Sales and Payment Management rules: completed orders less recorded refunds. Partial payments are not additional sales, and cancelled orders are excluded.
- Inventory reporting reflects batch-based physical quantities and reservations accurately; reservations are not physical Stock-Out transactions.
- Spoilage reporting uses actual recorded Spoilage Events, not predicted risk alone.
- No additional features such as scheduled email delivery, custom report builder, automatic sharing, or predictive business analytics are included in the initial scope.

**Not implemented**
- This is a requirements/documentation milestone only. No Reports UI, backend, database schema, report generator, PDF/Excel export, or print implementation has been created.


- For modules without an approved scope below, detailed fields, actions, filters, table columns, metrics, and workflows remain to be gathered.
- Do not invent operational rules from module names alone.

## B. Client Panel

The Client Panel must have a distinct ecommerce-style user experience.

| UI order | Navigation | Initial purpose |
|---:|---|---|
| 1 | Dashboard | Client landing/overview |
| 2 | Flower Catalog | Browse flowers |
| 3 | Shopping Cart | Review selected items |
| 4 | My Orders | View client orders |
| 5 | Order Tracking | Track order progress |
| 6 | My Payments | View payment information |
| 7 | My Profile | Manage client profile |

### Client UI notes

- Online-shop-style browsing and purchasing experience.
- Do not reuse the Supplier/Admin dashboard as the Client design.
- Client accounts are created manually by Supplier/Admin; public/self-service client registration is not part of the approved initial scope.
- Clients receive a temporary password from the account-creation process and must change it on first login.
- No email verification is required for this initial account flow.
- Checkout, guest shopping, and detailed ordering rules remain to be confirmed.

#### Client Management — approved scope (2026-11-02)

**Purpose:** Allow Supplier/Admin users to create and maintain client accounts, manage account status, and review each client's order and purchase history.

**Client information**
- Client ID — automatically generated.
- Full Name — required.
- Email Address — required and unique per client account.
- Contact Number — required.
- Address — required.
- Registration Date — recorded automatically.
- Account Status — Active or Inactive.

**Account creation and access**
- Supplier/Admin users create client accounts manually. Public/self-service client registration is not included in the initial scope.
- No email verification is required.
- The Admin assigns a temporary password when creating the account.
- The client uses the temporary password for the first login and must change it before continuing.
- Passwords must be securely hashed; plain-text password storage is prohibited.

**Features and controls**
- View all registered clients and each client's complete profile.
- Add a client manually, edit client information, and activate/deactivate client accounts.
- Search by Client ID, Full Name, or Email Address.
- Owner decision (2026-11-03): no Account Status or Registration Date filters or Reset control. Keep Show Entries, search, native column sorting and pagination.
- View the client's complete Order History and Purchase Summary.

**Confirmed business rules**
- Each email address can belong to only one client account.
- Inactive clients cannot place new orders.
- Existing orders and transaction history remain accessible after deactivation.
- Reactivating an account restores eligibility to place new orders.
- Client records with transaction history cannot be permanently deleted.
- Client Management owns client information and account status; Order Management owns order creation, processing, and order statuses.
- Order History is sourced from Order Management records.
- Purchase Summary is derived from order records and includes total order count, total purchase amount, completed orders, and pending/ongoing orders; summary figures are not manually maintained as separate totals.

## C. Module dependencies to investigate

These are analysis topics, not finalized business rules:
- Flower Management supplies the flower/product information used by inventory and catalog.
- Batch Management records individual stock lots and supports batch-level tracking.
- Inventory Management presents overall stock and stock movements.
- Spoilage Prediction uses batch-related information, subject to the eventual prediction design.
- Sales and payment workflows still need detailed planning. Delivery Management requirements are approved, including a system-configured fixed delivery fee and client-side status/schedule tracking.


#### User and Access Management — approved requirements

### User and Access Management — approved permissions and account lifecycle (2026-11-02)

#### Fixed role permissions

Permissions are fixed by the three initial system roles; individually configurable permission sets are excluded from the initial scope.

| Module / Function | Admin | Supplier/Staff | Delivery Personnel |
|---|---|---|---|
| Dashboard | Full access | Operational dashboard | Delivery-focused dashboard |
| Flower Management | Full access | View, Add, Edit, Deactivate | No access |
| Inventory Management | Full access | View, Stock-In, Stock-Out | No access |
| Batch Management | Full access | View and edit metadata | No access |
| Spoilage Prediction | Full access | View predictions and recommendations | No access |
| Client Management | Full access | View, Add, Edit, Activate/Deactivate | No access |
| Order Management | Full access | View, Confirm, Update Status, Cancel | No access |
| Delivery Management | Full access; manage and assign deliveries | Authorized operational access | Assigned deliveries only |
| Sales and Payment Management | Full access | Manage sales and payment operations | No access |
| Reports | Full access | No access | No access |
| User and Access Management | Full access | No access | No access |
| Audit Trail | Full access | No access | No access |

- Delivery Personnel may update delivery status and submit required Proof of Delivery only for deliveries assigned to their account.
- Delivery Personnel cannot modify orders, inventory, payments, delivery fees, or delivery assignments.
- Supplier/Staff cannot access Reports, User and Access Management, or Audit Trail.
- Enforce permissions on the server/backend, not only by hiding navigation items or UI controls.
- Supplier/Staff permissions are role-defined and are not individually configurable in the initial scope.

#### Account lifecycle rules

- Users may change their own passwords.
- Forgot-password/password-reset requests are handled by Admin. Admin issues a temporary password; the user must change it at next login.
- Admin alone may deactivate, reactivate, or change the role of an account.
- Admin alone may change a user's email address; the new address must remain unique.
- Deactivate accounts instead of permanently deleting them. Preserve associated records and audit history.
- Block login and invalidate active sessions when an account is deactivated.
- Record account creation, deactivation, reactivation, role changes, and Admin password resets in Audit Trail.
- Do not display or reveal passwords to Admin or other users; store only secure password hashes.
- Prevent deactivation of the last active Admin account.
- Account-creation email notifications are excluded from the initial scope.

#### Implementation status

These are approved requirements only. No User and Access Management UI, authentication implementation, backend authorization, session invalidation, or database schema has been implemented by this documentation update.

- Next Supplier/Admin planning module: Audit Trail.


## Audit Trail — finalized requirements (2026-11-02)

### Purpose and access
- Provide a centralized, chronological record of important operational, financial, administrative, and security-related system activities.
- Admin only may view, search, filter, export, and print Audit Trail records.
- Audit events are generated automatically by the system; ordinary users cannot manually create audit records.

### Activity coverage
Record important activities across these categories:
- Authentication: successful login, failed login, logout, password change, and password reset.
- Flower Management: flower created, updated, activated, and deactivated.
- Inventory Management: Stock-In, Stock-Out, and inventory record edits.
- Batch Management: batch created, metadata updated, and marked Spoiled.
- Spoilage Prediction: prediction generated.
- Client Management: client created, updated, activated, and deactivated.
- Order Management: order created, confirmed, status changed, and cancelled.
- Delivery Management: delivery created, assigned, reassigned, rescheduled, status changed, delivered/completed, and failed.
- Sales and Payment Management: selling price changed, Sales Record created, payment recorded/confirmed, and refund recorded.
- User and Access Management: account created, role changed, account deactivated/reactivated, and password reset.
- Include failed attempts for security-sensitive actions, not only successful actions.
- Ordinary page views and routine navigation are not included in the initial scope.

### Audit record fields
Each audit event should store, where applicable:
- Unique, automatically generated Audit ID.
- Server-side date and time.
- User ID, user-name snapshot, and role snapshot for the actor, when an authenticated account exists.
- Action and module/category.
- Affected Record ID, when applicable.
- Short description of the activity.
- Relevant previous values and new values for changes.
- Source IP address, when available.
- Result: Success or Failed.
- For unauthenticated events, retain available non-secret context even when no authenticated User ID exists.
- Never record passwords, temporary passwords, password hashes, or other authentication secrets.

### Audit log interface and retrieval
- Display audit records in a table, newest first.
- Provide search by User Name, User ID, Action, Module, and Record ID.
- Provide date filters: Today, Yesterday, Last 7 Days, Last 30 Days, and Custom Date Range.
- Provide filters by Module, User, Action, and Result (Success/Failed).
- Support sorting and pagination.
- Provide an activity detail view with the available actor, timestamp, action, module, affected record, description, previous/new values, IP address, and result.
- Support PDF export, Excel export, and direct printing of the filtered audit results.

### Integrity, retention, and security rules
- Audit records are append-only in the application: no user, including Admin, may edit or permanently delete them through the application.
- Corrections to business data create new audit events; they do not rewrite prior audit entries.
- Preserve audit history when related user accounts or business records are deactivated or otherwise changed.
- Use server-side date and time as the official event timestamp.
- Record the responsible actor and result; for unauthenticated activity, record the available context without inventing an account identity.
- Access is Admin only and must be enforced server-side.
- Keep records indefinitely in the initial scope. No automatic deletion or archival is included.
- Exclude real-time activity monitoring, email/SMS alerts, automatic suspicious-activity detection, advanced user-behavior analytics, and external log-storage integrations from the initial scope.

### Essential unresolved technical detail
- Define the actor-identification policy for events without an authenticated user (for example, failed login attempts): store no authenticated User ID and capture only safe, available context such as the submitted account identifier where appropriate, IP address when available, timestamp, and result. Never store submitted passwords or secrets.
- The append-only requirement is an application rule. Implementation design must also consider restricted database permissions and protected backups so ordinary application operations cannot silently rewrite or erase audit history.

### Implementation status
These requirements are finalized and documented only. No Audit Trail UI, event-capture implementation, export/print functionality, backend, or database schema has been implemented.

