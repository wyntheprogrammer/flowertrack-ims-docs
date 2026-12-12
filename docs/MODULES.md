# System Modules

**Current application module map — 2026-12-12**

The following reflects the routes, controllers, and services in the committed FlowerTrack application `main` branch. The detailed dated specifications retained below are historical design/approval notes; a statement in an older section that a module is only a prototype or has no backend must not override this current implementation map.

## 1. Supplier/Admin modules

| Module | Current implementation | Main capabilities |
|---|---|---|
| Dashboard | Implemented | Summary data, charts, current High/Critical spoilage alerts, links to authorized prediction review |
| Flower Management | Implemented | Stem/Bouquet catalog, product images/details, status management, catalog data |
| Inventory Management | Implemented | Stock-In, manual Stock-Out, unit conversions/settings, reservations, movement ledger |
| Batch Management | Implemented | Batch listing/details, storage metadata, quantity-derived status, history |
| Spoilage Prediction | Implemented | Daily observations, training, refresh, saved forecast records, four forecast views |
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
| Payment history | PaymentHistoryController |
| Client profile | ProfileController |

Public catalog/cart routes are distinct from authenticated Client-only order, tracking, payment, and profile routes. The storefront route group uses storefront session middleware.

## 3. Delivery Personnel

The authenticated `/delivery` route group is restricted to the Delivery role. It provides assigned-delivery listing, detail, proof access, and delivery actions. DeliveryService filters the delivery user's data to records assigned to that user.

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

