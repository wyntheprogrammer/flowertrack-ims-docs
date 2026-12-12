# Workflows

**Current application workflows — 2026-12-12**

These flows describe the implemented Laravel workflows and the approved business rules. Where a known implementation gap exists, it is identified rather than silently treated as intended behavior. For full business rules, see [BUSINESS_LOGIC.md](BUSINESS_LOGIC.md); for tables, see [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md).

## 1. Roles and entry points

- Public visitors browse the storefront under `/shop` and may use permitted catalog/cart/sign-in pages.
- Authenticated Clients use their own order, tracking, payment-history, and profile routes.
- Admin and Supplier users enter the operational panel under `/supplier`.
- Delivery users enter `/delivery`; their data is limited to assigned deliveries.
- Laravel middleware enforces authentication, active-account state, required password changes, current session, and role restrictions.

## 2. Catalog and pricing

1. Admin/Supplier creates or updates a catalog item as a Stem or finished Bouquet.
2. The item retains its product details, image, active state, and minimum-stock configuration.
3. Sales pricing is managed through the pricing workflow.
4. The storefront reads active catalog data and displays product details and prices.
5. Existing orders retain their item and price snapshots; later catalog price edits do not rewrite prior order totals.

## 3. Stock-In and batch creation

1. Authorized staff opens Inventory Management and records a stock receipt.
2. The server validates the flower/item, quantity, receiving unit, conversion factor, storage condition, and request identity.
3. The receipt transaction creates the batch and inventory operation/movement records.
4. The batch stores its receiving-unit and conversion snapshots; the normalized quantity is expressed in that item's base unit.
5. Inventory totals are derived from batch balances and the movement/reservation records. The application does not maintain an unrelated browser-owned stock total.

## 4. Order placement and reservation

1. A Client submits checkout, or authorized operational staff creates an order.
2. Laravel validates the client, item availability, quantities, fulfillment method, and request key.
3. The server calculates the authoritative item totals and configured delivery fee.
4. The order and item snapshots are saved.
5. Inventory reservations are created in the same database transaction.
6. Physical batch quantities remain unchanged at this stage. Available stock is on-hand less active reservations.
7. Repeated matching requests are safely replayed; a reused request key with different content is rejected.

## 5. Payment recording and confirmation

1. Staff records one payment for the order's exact full total.
2. Cash, GCash, and Bank Transfer are supported; non-cash methods require a payment reference.
3. The payment is saved as Pending. Recording payment does not create a sale or issue stock.
4. An authorized user confirms the payment after verification; the payment becomes Confirmed.
5. The system rejects partial, excessive, duplicate, or additional payments.
6. Payment confirmation is a financial event, not proof that a pickup customer collected goods or a delivery reached its destination.

## 6. Pickup fulfillment

**Approved rule:** Stock is issued only after staff confirms that the customer actually collected the order.

1. The order remains reserved while being prepared and while Ready for Pickup.
2. At actual customer collection, staff confirms pickup completion.
3. The fulfillment transaction consumes the reservation and issues the required Stem/Bouquet quantities using FIFO allocation.
4. A sale record and order completion timestamp are recorded.
5. Repeated completion must not issue stock twice.

**Known implementation gap:** The current pickup completion path can be reached after payment confirmation without a separate explicit actual-collection signal. Treat this as a defect to fix and test, not as a change to the approved rule.

## 7. Delivery fulfillment

1. A ready delivery order receives a delivery record.
2. Authorized staff assigns Delivery Personnel.
3. Delivery Personnel views only assigned deliveries and performs permitted dispatch/delivery actions.
4. Delivery proof is stored through Laravel's filesystem and accessed through an authorized route.
5. On successful delivery, the completion transaction consumes the reservation, issues stock, records the sale, completes the delivery, and updates the linked order.
6. Dispatch or an in-progress status does not deduct stock; successful delivery does.

## 8. Cancellation and refunds

- Cancellation before fulfillment releases the reservation; it does not create a compensating stock-in because stock was never issued.
- A full refund before stock-out can close/cancel an order and release its available reservation according to the service rules.
- Refund entries are stored separately against the original confirmed payment and are capped by the remaining refundable balance.
- Original payment, sale, and stock movement history must remain intact.
- **Known gap:** a refund after stock has been issued does not automatically restore inventory through a compensating return movement in every case. This needs a dedicated traceable return/restock workflow.

## 9. Daily observations and spoilage prediction

1. Stock-In creates a daily draft observation for the batch and Philippine date.
2. Relevant inventory movements rebuild that day's observation from the inventory ledger within the movement transaction.
3. Eligible successful Admin/Supplier login and logout activity triggers catch-up of missing completed Philippine dates, including dates with no movement. Today remains a draft.
4. Catch-up processes a bounded number of pending dates per event; failures remain pending and do not block authentication.
5. No periodic/date-based scheduler is configured. If no eligible login/logout occurs, catch-up waits.
6. Spoilage prediction reads completed, eligible observation history. PHP prepares a consistent input snapshot and invokes Python through Symfony Process using JSON.
7. Training results and forecast outputs are validated before being persisted. Input/model fingerprints prevent stale saved forecasts from being treated as current.
8. Saved daily forecast paths are presented through Daily, Weekly, Monthly, and Yearly views.
9. Dashboard current High/Critical alerts include only eligible current predictions; stale, missing, unsupported, invalid, and insufficient-data predictions are not counted as low risk.

## 10. Reports and audit

- Reports are Admin-only read operations over persisted orders, sales, payments, refunds, clients, and inventory data. They calculate summaries and do not create operational records.
- Audit middleware/services record relevant application activity using allowlisted snapshots. Credentials and authentication secrets are excluded.
- Audit Trail viewing is Admin-only.

## 11. Important workflow invariants

- Reservations are not physical stock deductions.
- Customer stock is issued only on actual pickup collection or successful delivery.
- Payment confirmation alone never proves fulfillment.
- Each order has one exact full payment record.
- Stock issue and financial history must be traceable and idempotent.
- Bouquet sales issue Bouquet units only; they do not deduct component stems.
- Refunds do not erase original payment, sale, or inventory history.
- Reports read operational records; they do not replace them.
- Python forecasting does not own database persistence.

