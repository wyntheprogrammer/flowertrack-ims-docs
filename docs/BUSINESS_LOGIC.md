# Business Logic

**Last reconciled:** 2026-12-28<br>
**Application source:** [wyntheprogrammer/flowertrack-ims](https://github.com/wyntheprogrammer/flowertrack-ims), `main`  
**Purpose:** This document records the approved business rules and the current application behavior. Where the code on `main` does not yet enforce an approved rule, the discrepancy is called out explicitly instead of silently redefining the rule to match the defect.

> **Status terminology:** An approved business rule is not automatically proof that the current application enforces it. “Implemented” refers to code present on application `main`; it does not by itself mean browser acceptance or production deployment has been completed.

## 1. Products: stems and supplier-made bouquets

The catalog supports two distinct product types:

- **Stem** — loose flowers sold and stocked as stems.
- **Bouquet** — a finished, pre-made bouquet received from the supplier and stocked as bouquets.

Rules:

- Stems and finished bouquets are separate stock items. Each has its own product code, description, category, minimum-stock threshold, price, and inventory batches.
- The base unit follows the product type: Stem products use stems; Bouquet products use bouquets.
- Each bouquet has a primary stem for forecasting. Multiple bouquets can share that stem. Each batch captures its stems-per-bouquet count. The system converts opening and spoiled quantities to stem equivalents for modeling only. It deducts physical stock in the product’s own unit.
- Supplier-made bouquets are received directly as finished Bouquet stock. No in-house assembly, bill of materials, or loose-stem deduction is implied.
- An order may contain both product types. Each order line snapshots product type, base unit, quantity, and price.
- Selling one bouquet deducts one finished Bouquet unit (or the ordered number of bouquets) only. Do not deduct its component stems again.

The current `flowers.product_type` column supports `Stem` and `Bouquet`. The current inventory batch records retain the receiving unit and conversion factor used for that receipt.

## 2. Inventory and batch management

### 2.1 Stock-In and available stock

- Inventory is batch-based. Each Stock-In creates a distinct batch with a unique batch code.
- Consolidated On-Hand is derived from usable batch remaining quantities; it is not an independently maintained stock number.
- Stock-In is accepted only for an Active catalog item.
- Receiving quantities are converted using the item's configured receiving-unit factor. The factor used is saved on the batch so later unit-setting changes do not rewrite historical receipts.
- Per-item unit settings provide Bunch, Bundle, and Box factors. Conversion is within the item's own base unit.
- The batch stores received date, original receiving quantity/unit, conversion factor, initial quantity, remaining quantity, storage condition, and remarks.
- Storage condition is captured for new Stock-In. The current UI uses Ambient/Chilled choices and preserves an existing custom value when editing; metadata edits can leave the value Unknown (null).
- Supplier/source is not captured as a batch field.

### 2.2 Reservations versus physical stock

- The current application creates reservations when an order is placed, while the new order is still Pending. Reservation creation is part of the order-submission transaction.
- A reservation reduces the quantity available for other orders, but it does not reduce physical On-Hand or batch remaining quantities.
- Available-to-allocate stock is usable physical stock less active reservations.
- Reject an order when its full quantity cannot be reserved. Do not oversell or create a pending-stock queue.
- Admin confirmation advances the order workflow; it does not create the initial reservation.
- Ready for Pickup, Ready for Delivery, and Out for Delivery are preparation/fulfillment states, not independent inventory deductions.
- A reservation is consumed when the corresponding order stock-out is actually fulfilled, or released when the order is cancelled before stock-out.

### 2.3 Stock-Out, FIFO, and manual movements

- Customer-order stock deductions must use the order reservation fulfillment workflow, not the manual Stock-Out form.
- Actual customer-order stock-out uses FIFO by received date and batch ID, and consumes the matching reservation in the same transaction.
- Manual Stock-Out is for **Spoilage** or **Other use**. It cannot be used to bypass customer-order reservation fulfillment.
- Spoilage and a specific-batch override require explanatory remarks.
- Manual Stock-Out cannot exceed usable physical stock after active reservations. Negative inventory is not allowed.
- FIFO may span multiple batches. A specific batch can be selected for a permitted manual Stock-Out; the override reason is recorded in movement remarks/metadata.
- Partial batch consumption is allowed. Depleted batches remain for traceability.
- Manual Stock-In, Stock-Out, receipt corrections, batch metadata changes, and order fulfillment are written to the inventory movement ledger. Corrections append a movement rather than erasing the original movement history.
- Receipt corrections cannot reduce a batch below already-consumed quantity or reduce product physical stock below active reservations.
- Every stock operation uses a unique request key and payload fingerprint to prevent duplicate/replayed writes from applying stock twice.

### 2.4 Batch status and retention

- Remaining quantity is controlled by Inventory operations, not by direct Batch Management edits.
- Available, partially used, and depleted states are derived from batch quantities.
- A batch is marked Spoiled when a Spoilage Stock-Out consumes its entire remaining quantity. A partial spoilage deduction leaves the usable remainder; it does not mark the batch fully spoiled.
- Ordinary consumption that empties a batch makes it Depleted, not Spoiled.
- Depleted and spoiled batch records and their movement history are retained.
- Batch metadata editing does not change physical stock, active reservations, or previously completed daily observations.
- The approved Batch UI uses search, Show Entries, native sorting, pagination, details/history, and metadata editing. The removed Flower/Status/Date filter row and separate Mark as Spoiled action must not be reintroduced without a new decision.

### 2.5 Removed harvest and expiry dates

**Current schema rule:** `inventory_batches` no longer has `harvest_date` or `expiry_date`; `batch_daily_observations` no longer has `harvest_date`. The November 24, 2026 migrations removed these columns.

- Do not require harvest/expiry dates for current Stock-In or Batch Management.
- Do not show expiry warnings or derive batch status from a harvest/expiry date.
- The batch's received date remains the receipt date and is used for FIFO ordering.
- Historical notes below that mention harvest/expiry are superseded and must not be used as current requirements.

## 3. Orders and fulfillment

### 3.1 Order creation and reservation

- Orders may be submitted by an authenticated Client or created by authorized Supplier/Admin staff.
- Each order has a unique order code, client snapshot, fulfillment method, item lines, monetary totals, status, and history.
- Supported fulfillment methods are Customer Pickup and Delivery.
- Each item line snapshots the catalog code/name, product type, base unit, quantity, unit price, and subtotal.
- Delivery requires an address; Customer Pickup does not.
- The order total is the item subtotal plus the applicable fee.
- A new order starts Pending. The current order-submission workflow checks available-to-allocate stock and creates its reservations in the same transaction as order creation.
- Admin confirmation changes the order's workflow status; it does not create the initial reservation.
- Order edits are limited to Pending or Confirmed orders that do not yet have a payment record. Item changes rebalance existing reservations atomically.
- A confirmed order cannot be edited after a payment record exists.
- Cancellation requires a reason and releases any active reservations. Cancelled orders and their histories are retained.
- Completed orders cannot be cancelled through ordinary Order Management.

### 3.2 Order status flow

The current application uses these business-facing states as applicable to the fulfillment method:

- Pending
- Confirmed
- Processing
- Ready for Pickup (Customer Pickup)
- Ready for Delivery (Delivery)
- Out for Delivery (Delivery)
- Delivered (Delivery)
- Completed
- Cancelled

Delivery records have their own delivery statuses and history. Do not treat a Delivery status as interchangeable with the linked Order status.

### 3.3 Approved customer-order stock-out trigger

This owner-approved rule supersedes earlier instructions that deducted stock at confirmation or when an order became Ready.

**Customer Pickup**
1. Confirmed reserves stock; it does not deduct physical stock.
2. Processing and Ready for Pickup mean the order is being prepared or is waiting for the customer.
3. Staff must confirm that the customer has actually collected the order.
4. Only then may the pickup order be marked Completed and its reservation fulfilled.
5. The stock-out, reservation consumption, order completion, and one sales record must be coordinated transactionally and idempotently.

**Delivery**
1. Confirmation reserves stock; it does not deduct physical stock.
2. Ready for Delivery, assignment, dispatch, and Out for Delivery do not deduct stock.
3. A successful Delivered action fulfills the reservation and records the stock-out using FIFO.
4. The linked order is completed when the required full payment is confirmed.
5. Failed delivery does not consume the reservation or stock. The delivery can be handled by Admin for rescheduling/reassignment.

**For both methods**
- Payment confirmation alone must never deduct stock.
- A repeated completion/delivery request must not deduct stock twice.
- Stock-out must consume the active reservation and write the inventory ledger movement in the same transaction.
- An order-linked sales record must be created at most once for the completed order.

**Known application discrepancy — needs a code fix.**

The approved Pickup rule above is **not fully enforced by the current application code on `main`**. In `OrderService::completePaidOrder()`, a paid pickup is currently eligible for completion while its status is Confirmed, Processing, or Ready for Pickup. The method is called after pickup status transitions and after payment confirmation. As a result, confirming payment before actual collection can issue reserved stock and complete the order too early.

Do not change the approved rule to match this behavior. The application needs a code fix and regression tests covering payment before collection, actual pickup completion, and duplicate completion. Until that is fixed, treat early paid-pickup stock-out as a known application defect.

## 4. Sales, payments, and refunds

### 4.1 Prices and sales records

- Supplier/Admin manages each catalog item's selling price in Sales and Payments.
- A price change applies to new orders only. Existing order lines keep their saved unit-price snapshots.
- One sales record is created for a completed order. It preserves the client/order identity, item snapshots, subtotal, fee, total, and completion time.
- A unique order relationship prevents more than one sales record for the same order.
- Sales reporting should derive sales from completed orders/sales records and account separately for recorded refunds. Cancelled orders are excluded.

### 4.2 One exact full payment per order

This owner-approved rule remains current and is enforced by the application:

- Each order accepts exactly one payment record.
- The payment amount must equal the entire order total, including the applicable delivery fee.
- Partial payments, installments, split payments, underpayments, overpayments, and second payments are prohibited.
- The amount is validated against the order total on the server; the client cannot supply its own authoritative total.
- A payment is initially Pending and remains unverified until an authorized Admin confirms the actual receipt/transfer/cash collection.
- Payment confirmation requires the payment amount to equal the full order total and the payment to be eligible for confirmation.
- Current payment methods are Cash, GCash, and Bank Transfer. Cash does not require a transfer reference; GCash and Bank Transfer require a reference.
- A Pending payment record blocks another payment and prevents editing the order.
- Payment status is separate from order fulfillment status.

**Status mapping in the application:**

| Payment record status | Order/client-facing payment label |
|---|---|
| No payment record or Pending | Unpaid |
| Confirmed | Paid |
| Refunded | Refunded |

The payment database status is not the same thing as the business-facing order payment label.

### 4.3 Refunds

- Only an Admin may record a refund.
- A refund must refer to a previously confirmed payment.
- Refunds are recorded as separate ledger rows. The original payment record and history are retained.
- A refund cannot exceed the remaining refundable amount.
- Multiple refund entries may be recorded against the one original payment, provided their cumulative amount does not exceed the original payment.
- The payment record is marked Refunded when a refund is recorded, including when the refund is partial. The refund ledger is the source for the actual cumulative amount refunded.
- A full refund before stock has been issued cancels the order and releases its active reservation.
- Refunds do not create a second payment or allow another collection for the same order.

**Approved stock-restoration rule:** if a refund/cancellation occurs after customer-order stock has already been issued, the corresponding quantity must be restored to inventory through a traceable inventory transaction, not by deleting or rewriting the original stock-out. The current `SalesPaymentService::refund()` only auto-cancels/releases stock when the refund is full and the order has not been stocked out; it does not automatically create a restock movement for an already-issued order. This post-fulfillment refund/restock path remains an application gap and must be implemented/verified before it is described as automated.

## 5. Delivery and delivery fees

### 5.1 Delivery workflow

- Only Delivery orders receive a linked delivery record. Customer Pickup does not create one.
- A delivery record is created when the order reaches Ready for Delivery.
- Admin assigns/reassigns an authorized active delivery user and may schedule the delivery.
- Dispatch is permitted only from an eligible assigned/scheduled state and when the linked order is Ready for Delivery.
- Delivery personnel may act only on deliveries assigned to their account.
- Dispatch moves the delivery/order into the Out for Delivery workflow.
- Successful delivery requires recipient details, remarks, and proof of delivery according to the delivery action validation.

- The assigned rider can then submit a full payment for verification. A transfer or GCash collection needs a reference and a second image. Each upload accepts JPEG, PNG or WebP up to 5 MB. Cash requires no payment photo. [Review permissions](WORKFLOWS.md#review-payment-and-delivery-photos).
- Successful Delivered performs the reserved stock fulfillment and records delivery completion. The linked order is then Completed when full payment is confirmed.
- Failed delivery requires a reason and remains in delivery history. It does not automatically cancel the order or release its reservation.
- Delivery tracking is status-based; GPS/live location tracking is not part of the current workflow.
- Client-facing delivery information must not expose delivery personnel's private contact details.

### 5.2 Delivery fee configuration

- The delivery fee is now stored in the database in the singleton `delivery_fee_settings` row, not merely deferred as an environment-only setting.
- The migration imports the legacy `ORDER_DELIVERY_FEE` value into that setting when the table is created.
- Admin-managed fee updates are audited and apply to new orders.
- Each order stores the fee used when it was created, preserving its commercial snapshot if the configured fee changes later.
- Customer Pickup has no delivery fee.
- New Delivery orders are unavailable until a fee has been configured.
- Do not calculate old order totals using the current fee setting; use the order's saved fee/total.

## 6. Spoilage and forecasting

### 6.1 Actual spoilage is an inventory transaction

- Actual spoilage is recorded manually through Inventory Stock-Out with reason Spoilage and explanatory remarks.
- Spoilage is a physical stock movement and is recorded in the inventory movement ledger against the affected batch.
- A partial spoilage Stock-Out reduces only the spoiled quantity; the remaining usable quantity stays in the batch.
- If the spoilage Stock-Out consumes the batch's entire remaining quantity, the batch is marked Spoiled in that transaction.
- A normal customer-order fulfillment or Other use movement is not an actual spoilage event.
- The application does not use a separate `spoilage_events` table as its source of truth. Actual spoilage is represented by Stock-Out movements with reason metadata; daily observations reconcile those movements.
- Predictions are advisory only. They do not automatically deduct stock, mark a batch Spoiled, change FIFO, or create spoilage movements.

### 6.2 Daily observations and catch-up

- Batch daily observations are derived from the inventory movement ledger, not manually invented from a harvest/expiry date.
- Stock-In creates a same-day draft for the batch in the configured observation timezone (Asia/Manila).
- Subsequent inventory movements rebuild the affected draft from the ledger within the inventory transaction.
- Customer-order fulfillment is treated as a stock release, not as spoilage. Only movements whose reason is Spoilage contribute to the spoiled quantity.
- Inventory movements update daily observations. The next ordinary movement can fill earlier gaps for that batch. Opening Spoilage Prediction or running `php artisan spoilage:train` also checks completed days. Login and logout only record authentication activity in this context. Eligible live drafts can affect forecasts today.

- Late inventory changes invalidate affected derived observations and rewind the closing checkpoint so the affected days can be verified again. A revision protects against advancing past a concurrent invalidation.
- General closing processes up to seven dates per pass by default. Incomplete work can be retried.
- See [Daily Observations](DAILY_OBSERVATIONS.md) for operational collection and reconciliation details.

<a id="flower-level-arima-forecasting"></a>

### 6.3 Flower-level ARIMA training and evaluation

The model groups eligible batch observations by primary stem and Manila date. Unlinked bouquets or batches missing the required conversion are excluded from the prediction plan.

`daily spoilage rate = total spoiled stem equivalents / total opening stem equivalents`

- Earlier days must be complete. Today’s valid ledger draft is eligible. See [daily eligibility](DAILY_OBSERVATIONS.md#prediction-eligibility) for treatment of untouched batches.

- Opening quantity must be positive and spoiled quantity must be between zero and opening quantity.
- Verified zero-spoilage days count. Missing calendar dates remain missing; they are not filled with zero.
- Training uses chronological 70/10/20 Training/Validation/Test partitions, with at least 30 Training days and nonempty Validation and Test sets (minimum 43 continuous observations).
- ADF is evaluated on Training data. Candidate ARIMA orders are selected using Validation RMSE, with MAE, AIC, and BIC as tie-breakers. Test data is held out for evaluation and is not used for model selection.
- The selected order and training metadata are saved in the flower's nullable `spoilage_model` JSON. Production refits the saved order against eligible available history; it does not rerun the candidate search for every forecast.
- If ARIMA is unavailable because the saved order is unusable, history is short/gapped, or fitting fails, the application uses the same flower's weighted historical spoiled/opening rate when available.
- Empty eligible history yields InsufficientData without a risk label.
- Forecast output is advisory and must not be presented as a guarantee of actual losses.

On opening or refreshing Spoilage Prediction, the page checks for changed stems, trains eligible ones in waves, then requests forecasts. The CLI can train independently of the browser. Both use input and engine fingerprints to skip unchanged models. Available CPU and memory limit parallel work. Model metadata lives in `flowers.spoilage_model` and batch results in `batch_spoilage_predictions`.

<a id="batch-age"></a>

### How batch age affects a seven-day advisory

Age means calendar days since the recorded receipt. Day zero is the receipt date. It does not measure time since harvest or establish a shelf life.

1. Laravel retains completed past observations grouped by receipt date within each stem and observation date. Opening and spoiled counts use stem equivalents. Today's eligible draft contributes to the daily ARIMA series but cannot teach a completed age outcome yet.
2. During training, `scripts/spoilage/batch_age.py` requires at least five distinct receipt dates. It reserves later deliveries for validation. An age needs three earlier and two later receipt groups. At least two ages must qualify. Earlier observations crossing the validation cutoff are excluded from the age fit.
3. Python pools losses by exposure and smooths each age rate toward the pooled baseline by adding the weight of one average-sized delivery. The age factor is the smoothed rate divided by the baseline. The profile is accepted only if its stock-weighted squared error on later deliveries is lower than the pooled baseline's. This comparison tests the age pattern, not the full ARIMA model.
4. For each of the next seven dates, Python multiplies the stem ARIMA rate by the factor for the batch's age on that date, capped at 100%. Missing ages keep their original daily rates. If no age qualifies, the history changed since training or the forecast uses the historical fallback, the batch keeps the unadjusted path.
5. Laravel compounds the seven daily rates, multiplies the resulting fraction by remaining stock in the batch's physical unit and classifies the fraction. The dashboard uses current saved batch estimates. The flower chart retains the original stem forecast and its own seven-day reference risk.

### 6.4 Forecast views and risk interpretation

- Forecasts start tomorrow in Manila. The same daily path supports 1 day, 7 days, 30 days and 12 rolling months. Quantities display as approximate whole units. Positive estimates below 0.5 display as less than one. Stored quantities keep their precision.
- The batch risk label remains based on the cumulative seven-day exposure, not the full annual horizon.
- Daily rates are accumulated as a cumulative loss fraction; for each daily rate (r), the cumulative fraction is (F = F + (1-F)r).
- The cumulative fraction is applied to the batch's current remaining quantity to estimate predicted quantity. This is a risk estimate, not an automatic inventory adjustment.
- Risk thresholds are: Low below 10%; Medium from 10% to below 25%; High from 25% to below 50%; Critical at 50% or above.
- Yearly output is a long-range extrapolation of daily rates, not a validated seasonal-demand model. It must not be described as an annual prediction of the current stock quantity.
- Two batches can have different estimated percentages but the same risk label. A new receipt has no automatic Low classification.

## 7. Client accounts and access

- Client login identity and account state are stored in `users`; client-specific contact details are stored in `clients`.
- Inactive clients cannot submit new orders. Existing order and transaction history is retained.
- Supplier/Admin staff manage client profiles and account status.
- The application supports Client-facing catalog, cart/checkout, order submission, order history/tracking, payment history, and profile workflows. Do not describe the Client storefront as merely deferred or as having no backend.
- Admin, Supplier, Client, and Delivery roles have distinct authorization boundaries. Enforce access on the server, not only by hiding navigation or buttons.
- Temporary-password and inactive-account rules are enforced by account/authentication workflows. Never store or expose plain-text passwords.
- Audit records retain historical actor display details when user relationships are later unavailable.

## 8. Audit trail

- Audit events are generated by application operations for relevant business, financial, administrative, and security actions.
- Audit records are append-only through normal application workflows; corrections create new events rather than rewriting prior events.
- Each event records the actor snapshot where available, module, action, result, description, affected record details, request context, and sanitized before/after values where appropriate.
- Never store passwords, password hashes, tokens, cookies, or raw request bodies in audit snapshots.
- Audit events are stored in `audit_events`; this is not a separate manually maintained activity log.
- Access is restricted by server-side authorization. Current code should be treated as the authority for the exact per-role access matrix; do not reuse older prototype permission tables without rechecking routes and policies.

## 9. Reports and business summaries

- Reports are read-only projections of operational source records. A report must not create or modify orders, payments, inventory movements, deliveries, client records, or spoilage transactions.
- The application contains a Report service/controller and report workflows; do not describe the reporting backend as absent.
- Distinguish physical On-Hand, active reservations, and available-to-allocate quantities.
- Sales, payment, and refund figures must distinguish completed sales from payments received and refunds recorded. Do not count a payment as a second sale.
- Actual spoilage reports must use recorded Spoilage movements/derived observations. ML risk estimates are not actual spoilage.
- Presentation/report periods may include Daily, Weekly, Monthly, and Yearly views where supported by the relevant report; these views do not change the seven-day basis of the spoilage risk label.

## 10. Implementation and reconciliation notes

This document describes business rules, not a substitute for source code, migrations, automated tests, or browser acceptance. The following known mismatches must be resolved in the application before claiming full conformance:

1. **Pickup completion trigger:** `OrderService::completePaidOrder()` currently allows payment-confirmed pickup orders to complete from Confirmed, Processing, or Ready for Pickup. Fix it so stock-out happens only after actual collection is explicitly confirmed, then add regression tests.
2. **Post-fulfillment refund/restock:** a full refund after stock-out does not automatically create a compensating inventory movement. Implement a traceable restock/return decision and test partial/full refund scenarios without rewriting original ledger history.
3. **Legacy observation metadata:** `BatchObservationService` still compares legacy `harvest` metadata keys in movement snapshots even though the current batch/observation schema no longer has harvest-date columns. Confirm whether this is harmless backward-compatibility code or remove it with appropriate regression coverage.

When these issues are fixed, update this document and the related module/requirements docs from the verified application behavior. Do not mark a known gap as implemented merely because the intended rule is written here.
