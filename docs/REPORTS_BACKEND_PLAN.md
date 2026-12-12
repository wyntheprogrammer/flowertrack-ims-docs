# Reports Backend — Implementation Reference

**Last reconciled:** 2026-12-12  
**Application baseline:** `wyntheprogrammer/flowertrack-ims` on `main`  
**Status:** Backend and client integration are implemented. Feature tests are present. This document records the implementation and remaining contract differences; it does not claim that tests were executed during this documentation update.

## 1. Current implementation

The Reports page is an Admin-only, read-only reporting feature with seven report types:

1. Sales
2. Payments
3. Inventory
4. Orders
5. Delivery
6. Clients
7. Spoilage

The page loads a canonical server-generated snapshot from `GET /supplier/reports/data`. The frontend validates the snapshot before replacing the previously loaded data. Refresh is explicit; exports use the currently loaded snapshot rather than fetching a different dataset.

### Main application files

| Responsibility | File |
|---|---|
| Reports page | `resources/views/supplier/reports.blade.php` |
| Reports frontend, validation, table, metrics, and exports | `resources/js/supplier/reports.js` |
| Reports controller | `app/Http/Controllers/Supplier/ReportController.php` |
| Read-only data aggregation | `app/Services/ReportService.php` |
| Admin-only route definitions | `routes/web.php` |
| Feature coverage | `tests/Feature/ReportBackendTest.php` |

The controller returns JSON with private/no-store cache headers and `X-Content-Type-Options: nosniff`. The service independently checks that the actor is an active Admin who is not required to change their password. The route is also inside the Admin-only middleware group.

## 2. Implemented report data rules

### Sales

- Rows come from persisted `SalesRecord` records, not payment confirmations or current order totals.
- Gross sales use the stored sale total in integer cents.
- Recorded refunds are aggregated against the sale's payment and subtracted from gross.
- Refunds are shown against the original sale completion date, using the sale record's completion timestamp.
- The service rejects refund totals greater than the recorded sale amount.

### Payments

- Rows come from `OrderPayment` records.
- Original payment amounts remain visible after refunds.
- Pending payments have zero verified collection.
- Confirmed and Refunded payments retain the original verified amount; recorded refunds are shown separately and subtracted for net collection.
- Payment dates use the original payment record timestamp. Refunds are not presented as a separate cash-period transaction in this report.
- Amounts and aggregate calculations use integer cents and reject unsafe numeric totals.

### Inventory

- Physical on-hand quantity is aggregated from non-spoiled inventory batches.
- Active reservations are reported separately.
- Available quantity is on-hand less active reservations. Negative availability is preserved rather than clamped.
- Stem and Bouquet units remain separate; the frontend calculates metrics by unit and does not combine unlike quantities.
- Minimum stock and stock status are included.

### Orders

- Rows come from actual order records and display order ID, client name, order date, fulfillment method, current order status, and stored order total.
- Order totals are not used as completed sales; the Sales report uses persisted Sales Records.

### Delivery

- Rows come from actual Delivery records associated with Delivery-method orders.
- Pickup orders are excluded.
- The report includes delivery ID, order, client, scheduled date, assigned personnel, and current delivery status.
- The current report is a status snapshot, not a historical delivery-attempt or performance-period report.

### Clients

- Rows come from Client records whose linked user has the Client role.
- Client identity is keyed by client ID, not display name.
- The report displays current linked-user name, email, and active state.
- Order count currently counts all orders associated with the client, regardless of order status.
- Net purchases aggregate persisted completed sales less recorded refunds, keyed by client ID.

### Spoilage

- Rows come only from negative Stock-Out inventory movements whose metadata reason is `Spoilage`.
- Forecasted risk or predicted spoilage is not counted as actual spoilage.
- The report includes movement ID, recorded date, item, batch, unit, quantity, and remarks.
- The unit is taken from the batch's receiving-unit snapshot and remains Stem or Bouquet.

## 3. Frontend behavior

The Reports frontend:

- Fetches the authenticated endpoint with same-origin credentials.
- Validates the full snapshot, required report arrays, row field types, integer-safe numeric values, sales/payment reconciliation, and supported stock units before accepting it.
- Retains the previous snapshot if refresh fails after a successful load.
- Displays loading and refresh-failure states.
- Uses DataTables for searching, sorting, and page length.
- Builds summary metrics from the selected report's rows.
- Uses the same loaded snapshot for PDF, Excel, and Print exports.
- Uses jsPDF, jsPDF-AutoTable, and ExcelJS for exports.

The report definitions explain the meaning and limits of each dataset in the UI. In particular, the Payments report is not a cash-period statement, and the Delivery report is not a historical attempt-performance report.

## 4. Feature test coverage in the application repository

`tests/Feature/ReportBackendTest.php` creates a named in-memory SQLite connection and builds the required schema for isolated tests. It skips when `pdo_sqlite` is unavailable. The test file covers:

- Empty datasets returning all seven report sources without invented rows or database writes.
- Reconciliation of report rows with actual module records.
- Gross, refund, and net sales calculations.
- Pending, verified, and refunded payment calculations.
- Stem/Bouquet separation, active reservations, and negative availability.
- Delivery filtering and actual spoilage movement selection.
- Client identity separation when display names match.
- Historical sale totals remaining unchanged after current selling-price changes.
- Asia/Manila date handling and attribution of refunds to the original sale date.
- Admin-only service and route access, including inactive Admin and forced-password-change restrictions.
- Read-only behavior by comparing database snapshots before and after report generation.

The presence of these tests is verified from the repository source. Their execution status must be established by running the test suite in the target environment; this documentation update does not claim a test run.

## 5. Known contract differences and follow-up review

The following differences should remain visible until intentionally resolved:

1. **Orders report payment state:** The earlier report contract called for payment state to appear independently from order status. The current service's Orders rows expose order status and fulfillment method but do not include a payment-status field. The frontend note describes the distinction conceptually, but the payload does not yet provide that field.
2. **Client order count:** The earlier contract described associated order counts without explicitly defining inclusion. The current implementation counts every order for the client, including cancelled orders. Keep this definition explicit or revise it with an approved business decision.
3. **Delivery reporting period:** The current Delivery report shows the scheduled date and current status. It does not calculate historical status transitions or actual delivery-attempt performance.
4. **Payments period interpretation:** Refund totals are shown against the original recorded payment row. This is a cumulative-to-date view, not a period cash-flow statement.
5. **Post-fulfillment refunds:** The report reflects recorded financial refunds. It does not itself restore inventory or create compensating inventory movements; that behavior belongs to the operational refund/inventory workflow.

Do not silently change these definitions while making UI or report enhancements. Confirm the intended business rule, update the service and tests, then update this document.

## 6. Maintenance and verification

When changing Reports:

1. Inspect the current migrations, models, service, controller, routes, Blade view, and frontend before editing.
2. Keep the endpoint read-only and Admin-only. Do not expose credentials or private user fields.
3. Preserve integer-cent calculations and reject unsafe totals rather than relying on floating-point currency arithmetic.
4. Preserve one-snapshot consistency across the table, summary metrics, PDF, Excel, and Print.
5. Keep actual spoilage movements separate from predictions and keep Stem/Bouquet quantities separate.
6. Add or update isolated feature tests for each changed business rule.
7. Run the relevant PHP tests and frontend build in the application environment, and record actual command results.
8. Update this reference and the current project progress/changelog only after the implementation change is accepted.

## 7. Historical planning note

This document was originally prepared on 2026-11-07 as a source-review and implementation plan. The plan has since been superseded by the implementation described above. The original proposed sequence is retained here as maintenance guidance, not as a statement that the backend is still unimplemented.
