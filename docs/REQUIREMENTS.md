# Requirements

**Current implementation baseline — 2026-12-12**

This section is the current reference for what the committed application implements and the business rules that remain approved. Older dated decisions and detailed prototype requirements below are retained as project history; where they conflict with this section or the current [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md), they are superseded and must not be treated as current implementation status.

## 1. Product and architecture requirements

- FlowerTrack IMS is a Laravel web application with distinct Supplier/Admin, Client Storefront, and Delivery Personnel experiences.
- PHP is constrained to `^8.3`; the application uses Laravel 13 (Composer constraint `^13.17`), Blade, JavaScript, Bootstrap, Vite, and a MySQL-compatible database. The documented local baseline is MariaDB.
- The browser is not authoritative for prices, totals, payment state, stock, permissions, or fulfillment. Laravel validates and enforces business rules.
- Python is an implemented runtime dependency for spoilage forecasting, invoked by PHP as a local process using JSON. It is not a separate deployed microservice.
- The application and documentation repositories are separate. The application repository's committed `main` branch is the implementation source of truth.

## 2. Current module and capability baseline

| Area | Current capability | Access |
|---|---|---|
| Dashboard | Operational summary, charts, and current High/Critical spoilage alerts | Admin, Supplier |
| Flower Management | Stem/Bouquet catalog records, product details, images, active status, and pricing integration | Admin, Supplier |
| Inventory Management | Stock-In, manual Stock-Out, unit settings/conversions, reservations, movement history, and ledger-backed quantities | Admin, Supplier |
| Batch Management | Batch details, storage metadata, quantity-derived states, and batch history | Admin, Supplier |
| Spoilage Prediction | Observation-backed history, model training, automatic refresh, saved daily paths, and Daily/Weekly/Monthly/Yearly views | Admin, Supplier |
| Client Management | Client records, account status, and administrative password reset | Admin, Supplier; reset is Admin-only |
| Order Management | Order creation/editing/actions, reservations, status history, pickup/delivery method | Admin, Supplier |
| Delivery Management | Delivery records, assignments, actions, proof handling, history, and fee settings | Admin, Supplier; fee setting is Admin-only |
| Sales and Payments | Price management, one full payment record, confirmation, receipts/proofs, and refunds | Admin, Supplier; refunds are Admin-only |
| Reports | Read-only reporting datasets for sales, payments/refunds, orders, clients, and inventory | Admin |
| User Management | Operational account creation, editing, status, and password reset | Admin |
| Audit Trail | Audit event retrieval and review | Admin |
| Client Storefront | Public catalog/product pages, sign-in, cart, checkout, order history, tracking, payment history, and profile | Public pages plus authenticated Client routes |
| Delivery Personnel | Assigned-delivery list/details, proof access, and delivery actions | Assigned Delivery user |

The table describes routed application capabilities, not a claim that every possible browser, production, or real-data acceptance test has been completed.

## 3. Approved business requirements

### 3.1 Catalog and units

- The shop sells loose flower **Stems** and supplier-made finished **Bouquets** as distinct catalog and stock items.
- Each item has its own product identity, base unit, price, stock threshold, and batches.
- Bouquet receipts are received as finished Bouquet units. No shop assembly, bill of materials, or component-stem deduction is part of the approved scope.
- Mixed orders may contain both stems and bouquets. Quantities, reservations, and stock deductions use each item's own base unit.

### 3.2 Inventory and batches

- Stock-In creates a batch and records the receiving quantity, unit, conversion factor, storage condition, and normalized stock quantity.
- Stock-On-Hand, reserved quantity, and available quantity are distinct.
- Order placement reserves stock; it does not deduct physical stock.
- FIFO is the default batch allocation for fulfillment and supported stock-out operations.
- Manual Stock-Out requires a supported purpose and remarks. Spoilage is recorded as an actual inventory movement, not by a separate batch Mark as Spoiled action.
- Batch states are derived from quantities and spoilage records. Depleted and spoiled records remain available for traceability.
- Receipt/unit conversion snapshots preserve the values used at the time of receipt.

### 3.3 Order fulfillment and stock issue

- A pickup order is fulfilled only after actual customer collection is confirmed.
- A delivery order is fulfilled only after successful delivery.
- Payment confirmation, Ready for Pickup, Ready for Delivery, Processing, and Out for Delivery do not by themselves authorize customer stock deduction.
- Fulfillment consumes the reservation, issues the relevant Stem/Bouquet quantities, records a sale, and must be idempotent.
- Cancellation before stock issue releases the reservation.
- **Known implementation gap:** the current pickup completion path requires review because payment confirmation can reach the pickup completion routine without a separate explicit collection signal. The approved rule remains actual collection; do not reinterpret the rule to match the defect.

### 3.4 Payments and refunds

- Each order accepts one payment for its exact full total. Partial, split, installment, underpayment, overpayment, and second payment records are prohibited.
- Supported methods are Cash, GCash, and Bank Transfer. Non-cash payments require a reference.
- A recorded payment is Pending until verified; confirmation marks it as Confirmed. A payment confirmation does not itself prove physical fulfillment.
- Refunds are separate records against the original confirmed payment and cannot exceed the remaining refundable balance. Original payment and sales history are retained.
- **Known implementation gap:** post-fulfillment refunds do not automatically create a compensating restock movement in every case. A traceable return/restock workflow is required before treating this as fully automated.

### 3.5 Daily observations and spoilage forecasting

- Daily batch observations are derived from inventory activity and are stored in the observation tables.
- Stock-In creates the current-day draft; eligible inventory movements rebuild the same day's observation from the ledger within the transaction.
- Successful eligible Admin/Supplier login and logout catch up missing completed Philippine dates, including zero-movement dates. Today remains a draft. There is no periodic/date-based scheduler.
- Forecasting uses persisted observation history and the Python process integration. Insufficient data or invalid/unavailable results must not be represented as a fabricated low-risk prediction.
- Saved daily forecast paths support Daily, Weekly, Monthly, and Yearly presentation. Dashboard alerts use current eligible High/Critical forecasts; stale or unsupported predictions are excluded.

### 3.6 Access and audit

- Admin, Supplier, Delivery, and Client access are enforced server-side through route middleware and account/session checks.
- Delivery users can access only deliveries assigned to them.
- Reports, User Management, Audit Trail, refund actions, and delivery-fee configuration have Admin-only restrictions where defined by the routes.
- Audit snapshots use allowlisted business fields and must not expose passwords, hashes, tokens, or other authentication secrets.

## 4. Release and validation requirements still open

- Complete any outstanding real-browser acceptance for automatic prediction refresh, including unchanged inputs, changed stock/history, and unavailable forecasts.
- Finish any outstanding export and responsive/mobile acceptance checks.
- Evaluate forecasting with representative real operational data and held-out evaluation. Synthetic/presentation data does not establish real-world accuracy.
- Confirm production hosting, Python runtime availability, cache/timeout configuration, filesystem permissions, secrets, backup/restore, security hardening, and operational monitoring.
- Review and close the documented pickup stock-out and post-fulfillment refund/restock implementation gaps.
- Do not add physical stock counting/adjustment, bouquet production/BOM, GPS tracking, public self-registration, or other deferred scope without explicit approval.

## 5. How to read the retained historical requirements

The remainder of this file preserves earlier owner decisions, prototype specifications, and dated implementation notes. They are useful for understanding why a requirement exists, but some were written before the current Laravel services and routes were implemented. When an old paragraph says a backend, module, or workflow is “not implemented,” compare its date with the current baseline above and the current application `main` branch. Do not use an old prototype note as evidence of current status.

For current schema details, see [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md). For operational rules and known code gaps, see [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md). For current architecture, see [SYSTEM_ARCHITECTURE.md](SYSTEM_ARCHITECTURE.md).

---

