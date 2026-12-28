# Database Schema

**Last verified:** 2026-12-28<br>
**Source of truth:** The application repository's committed migrations on `main`.  
**Application repository:** [wyntheprogrammer/flowertrack-ims](https://github.com/wyntheprogrammer/flowertrack-ims)  
**Status:** Implemented schema. This document describes the final schema after all migrations currently committed to `main`; it is not a proposed or placeholder design.

> **Important:** Laravel migrations are cumulative. The earliest migration for a table may contain columns that later migrations remove or modify. Read the complete migration sequence before treating an initial migration as the current schema. This document records the final state, not the historical state at table creation.

## 1. Schema conventions

- Primary keys are Laravel auto-incrementing `id` columns unless noted otherwise.
- Tables using Laravel timestamps have `created_at` and `updated_at`, unless specifically noted.
- Monetary values are stored as integer cents (or a column ending in `_cents`), not floating-point amounts.
- Foreign-key deletion behavior is intentional. Most business records restrict deletion so historical transactions remain intact; selected actor/user references use `nullOnDelete()`.
- Inventory and finance operations use unique request keys and request hashes to make retried writes idempotent.
- JSON columns store structured snapshots or metadata. They should not be treated as substitutes for the relational records that own the transaction.

## 2. Application and account tables

### `users`

Application accounts for supplier-side users and client accounts.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `name` | String | Display name |
| `email` | String, unique | Login identity |
| `role` | String(30), default `client` | Application role |
| `is_active` | Boolean, default `true` | Account availability |
| `email_verified_at` | Nullable timestamp | Laravel verification field |
| `password` | String | Hashed password |
| `must_change_password` | Boolean, default `true` | Forces password change when required |
| `remember_token` | Nullable token | Laravel remember-me support |
| `created_at`, `updated_at` | Timestamps | |

The role and account-state columns were added by a later migration. Do not document the original users migration as the final users schema.

### `clients`

Client profile and contact information linked to a login account.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `code` | String(30), unique | Client code |
| `user_id` | Foreign key, unique, references `users.id` | Restricts user deletion |
| `phone` | String(30) | |
| `address` | String(500) | |
| `created_at`, `updated_at` | Timestamps | |

Account identity and active status remain on `users`; `clients` stores the client-specific profile.

## 3. Flower catalog and pricing

### `flowers`

Catalog identity for products sold by the business.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `code` | String(30), unique | Product code |
| `name` | String(150) | |
| `product_type` | Enum: `Stem`, `Bouquet`; default `Stem` | Product type |
| `category` | String(100) | |
| `minimum_stock` | Unsigned integer, default `1` | Low-stock threshold |
| `description` | Text | |
| `image_path` | Nullable string | Catalog image path |
| `status` | Enum: `Active`, `Inactive`; default `Active` | |
| `spoilage_model` | Nullable JSON | Stem order, evaluation metrics, training fingerprints and optional `age_profile` factors |
| `component_stem_flower_id` | Nullable FK to flowers | Primary stem used for bouquet forecasting. Indexed and shared across bouquets. |
| `created_at`, `updated_at` | Timestamps | |

The `bouquet_stems` table records catalog links with composite primary key `(bouquet_id, stem_id)`. Both reference flowers with cascading deletion of the link. The model uses the primary stem rather than counting every linked variety.

The nullable `spoilage_model` column was added after the original flower table migration.

### `flower_prices`

One current price record per flower.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `flower_id` | Foreign key, unique, references `flowers.id` | Restricts flower deletion |
| `price_cents` | Unsigned big integer | Price in cents |
| `created_at`, `updated_at` | Timestamps | |

## 4. Inventory

### `inventory_unit_settings`

Per-flower receiving-unit conversion settings.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `flower_id` | Foreign key, unique, references `flowers.id` | Restricts flower deletion |
| `bunch_factor` | Unsigned integer, default `10` | |
| `bundle_factor` | Unsigned integer, default `20` | |
| `box_factor` | Unsigned integer, default `100` | |
| `created_at`, `updated_at` | Timestamps | |

Conversion settings affect future receipts. Each batch stores its own receiving unit and conversion factor so that changing settings does not rewrite historical quantities.

### `inventory_batches`

Received stock grouped into batches.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `flower_id` | Foreign key, references `flowers.id` | Restricts flower deletion |
| `code` | String(30), unique | Batch code |
| `received_date` | Date | Date stock was received |
| `received_quantity` | Unsigned integer | Quantity in the receiving unit |
| `receiving_unit` | String(20) | Unit used at receipt |
| `conversion_factor` | Unsigned integer | Conversion captured for this batch |
| `stems_per_bouquet` | Nullable unsigned integer | Forecast conversion recorded at receipt |
| `initial_quantity` | Unsigned integer | Initial normalized stock quantity |
| `remaining_quantity` | Unsigned integer | Remaining normalized stock quantity |
| `spoiled` | Boolean, default `false` | Batch spoilage flag |
| `storage_condition` | Nullable string(30) | Recorded storage condition |
| `remarks` | Nullable text | |
| `created_at`, `updated_at` | Timestamps | |

**Final-schema clarification:** `harvest_date` and `expiry_date` are not columns in the current schema. They were present in the original batch migration and were subsequently removed by the November 24, 2026 migrations. Do not add them to current forms, queries, or schema descriptions unless a new migration reintroduces them.

Index: `(flower_id, received_date, id)` for batch ordering/FIFO access.

### `inventory_operations`

Idempotency and actor/result record for a stock operation.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `request_key` | UUID, unique | Retry/idempotency key |
| `payload_hash` | String(64) | Detects a changed payload for a reused key |
| `flower_id` | Foreign key, references `flowers.id` | Restricts flower deletion |
| `kind` | String(30) | Operation kind |
| `actor_id` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `actor_name` | String(255) | Historical actor display snapshot |
| `result` | Nullable JSON | Stored operation result |
| `created_at`, `updated_at` | Timestamps | |

### `inventory_movements`

Append-only stock movement ledger.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `operation_id` | Foreign key to `inventory_operations.id` | Restricts deletion |
| `batch_id` | Foreign key to `inventory_batches.id` | Restricts deletion |
| `flower_id` | Foreign key to `flowers.id` | Restricts deletion |
| `type` | String(30) | Movement type |
| `quantity` | Signed big integer | Direction is represented by the signed quantity/type contract |
| `remarks` | Nullable text | Reason or explanation |
| `metadata` | Nullable JSON | Additional movement context |
| `created_at`, `updated_at` | Timestamps | |

Indexes: `(flower_id, created_at, id)`, `operation_id`, and `batch_id`.

Movement corrections are recorded as new ledger entries; the original movement history is not edited away.

### `inventory_reservations`

Stock reservations associated with a reference such as an order item fulfillment key.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `flower_id` | Foreign key to `flowers.id` | Restricts deletion |
| `reference` | String(100) | Reservation reference |
| `quantity` | Unsigned integer | |
| `status` | Enum: `Active`, `Consumed`, `Released`; default `Active` | |
| `created_at`, `updated_at` | Timestamps | |

Unique constraint: `(flower_id, reference)`. Index: `(flower_id, status)`.

## 5. Orders and payments

### `orders`

Order header and commercial totals.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `code` | String(30), unique | Order code |
| `request_key` | UUID, unique | Submission idempotency key |
| `request_hash` | String(64) | Submission payload hash |
| `client_id` | Foreign key to `clients.id` | Restricts client deletion |
| `client_code`, `client_name`, `client_email` | Snapshot strings | Historical client details |
| `method` | String(30) | Fulfillment method |
| `address` | Nullable string(500) | Delivery address when applicable |
| `notes` | Nullable string(1000) | |
| `status` | String(30), default `Pending` | Order workflow status |
| `subtotal_cents`, `fee_cents`, `total_cents` | Unsigned big integers | Monetary snapshots |
| `delivery_fee_snapshot_cents` | Nullable unsigned big integer | Added by delivery-fee settings migration; order-level fee snapshot |
| `stocked_out` | Boolean, default `false` | Guards stock fulfillment |
| `completed_at` | Nullable timestamp | Completion time |
| `created_at`, `updated_at` | Timestamps | |

Index: `(status, id)`.

### `order_items`

Products and quantities included in an order.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `order_id` | Foreign key to `orders.id` | Restricts deletion |
| `flower_id` | Foreign key to `flowers.id` | Restricts deletion |
| `flower_code`, `name` | Snapshot strings | Historical catalog identity |
| `product_type`, `base_unit` | Strings | Product type and stock unit snapshot |
| `quantity` | Unsigned integer | |
| `unit_price_cents`, `subtotal_cents` | Unsigned big integers | |
| `fulfillment_key` | UUID, unique | Idempotent fulfillment reference |
| `created_at`, `updated_at` | Timestamps | |

Unique constraint: `(order_id, flower_id)`.

### `order_histories`

Order status and action history.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `order_id` | Foreign key to `orders.id` | Restricts deletion |
| `status` | String(30) | Recorded status |
| `note` | String(1000) | |
| `actor_id` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `actor_name` | String(255) | Historical actor name |
| `created_at`, `updated_at` | Timestamps | |

### `order_payments`

One payment record per order.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `order_id` | Foreign key, unique, to `orders.id` | Enforces one payment record per order |
| `code` | String(30), unique | Payment code |
| `method` | String(30) | Payment method |
| `amount_cents` | Unsigned big integer | |
| `status` | String(20), default `Pending` | Payment record status |
| `reference` | Nullable string(100) | |
| `remarks` | Nullable text | |
| `confirmed_by` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `confirmed_at` | Nullable timestamp | |
| `created_at`, `updated_at` | Timestamps | |

### `sales_records`

Immutable commercial snapshot for a completed order.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `order_id` | Foreign key, unique, to `orders.id` | One sales record per order |
| `client_id` | Foreign key to `clients.id` | Restricts deletion |
| `code` | String(30), unique | Sales record code |
| `client_name`, `client_code` | Snapshot strings | |
| `items` | JSON | Item snapshot |
| `subtotal_cents`, `fee_cents`, `total_cents` | Unsigned big integers | |
| `completed_at` | Timestamp | |
| `created_at`, `updated_at` | Timestamps | |

## 6. Delivery

### `deliveries`

Delivery fulfillment record associated with an order.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `code` | String(30), unique | |
| `order_id` | Foreign key, unique, to `orders.id` | Restricts deletion |
| `assigned_to` | Nullable foreign key to `users.id` | Restricts deletion |
| `status` | String(30), default `Pending` | |
| `scheduled_at` | Nullable date-time | |
| `recipient_name` | Nullable string(120) | |
| `proof_path` | Nullable string | Private delivery image under `delivery-proofs/` on the local disk |
| `remarks` | Nullable text | |
| `dispatched_at`, `delivered_at` | Nullable date-times | |
| `created_at`, `updated_at` | Timestamps | |

Index: `(status, scheduled_at)`.

### `delivery_histories`

Idempotent history of delivery actions.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `delivery_id` | Foreign key to `deliveries.id` | Restricts deletion |
| `request_key` | UUID, unique | |
| `request_hash` | String(64) | |
| `action`, `status` | String(30) | |
| `note` | Text | |
| `actor_id` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `actor_name` | String | Historical actor name |
| `metadata` | Nullable JSON | |
| `created_at`, `updated_at` | Timestamps | |

## 7. Finance and refunds

### `finance_operations`

For `kind = delivery_payment`, `metadata.proof_path` holds the private `payment-proofs/` image path when a photo was uploaded. Match `order_id` and `payment_id` to the receipt. The rider is identified by `actor_id`. The separate delivery photo belongs to `deliveries.proof_path`.

Idempotency and audit context for finance operations.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `request_key` | UUID, unique | |
| `request_hash` | String(64) | |
| `reference_key` | Nullable string(64), unique | External/business reference when supplied |
| `kind` | String(30) | Operation kind |
| `actor_id` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `order_id` | Nullable foreign key to `orders.id` | Restricts deletion |
| `payment_id` | Nullable foreign key to `order_payments.id` | Restricts deletion |
| `flower_id` | Nullable foreign key to `flowers.id` | Restricts deletion |
| `result_id` | Nullable unsigned big integer | Result record identifier |
| `metadata` | Nullable JSON | |
| `created_at`, `updated_at` | Timestamps | |

### `payment_refunds`

Refund ledger entries associated with a payment.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `code` | String(30), unique | Refund code |
| `payment_id` | Foreign key to `order_payments.id` | Restricts deletion |
| `amount_cents` | Unsigned big integer | Refund amount |
| `reason` | String(500) | |
| `actor_id` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `actor_name` | String(255) | Historical actor name |
| `created_at`, `updated_at` | Timestamps | |

The payment table's unique `order_id` and the refund ledger serve different purposes: an order has one payment record, while that payment can have refund ledger entries subject to application-level refundable-balance validation.

## 8. Delivery-fee configuration

### `delivery_fee_settings`

Singleton setting row for the configured delivery fee.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Unsigned tiny integer, primary key | Migration seeds row `1` |
| `fee_cents` | Nullable unsigned big integer | Configured fee in cents |

The migration imports the legacy `ORDER_DELIVERY_FEE` environment value into this table and adds `orders.delivery_fee_snapshot_cents`. The order snapshot preserves the fee used for the order even if the setting changes later. The application service defines the current read/update behavior; see the delivery-fee service in the application repository.

## 9. Batch observations and spoilage forecasting

### `batch_daily_observations`

One daily operational observation per inventory batch.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `batch_id` | Foreign key to `inventory_batches.id` | Restricts deletion |
| `flower_id` | Foreign key to `flowers.id` | Restricts deletion |
| `observation_date` | Date | Observation day |
| `received_date` | Date | Batch receipt date snapshot |
| `storage_condition` | Nullable string(30) | |
| `base_unit` | String(20) | |
| `opening_quantity` | Unsigned integer | |
| `spoiled_quantity` | Unsigned integer, default `0` | |
| `released_quantity` | Unsigned integer, default `0` | |
| `closing_quantity` | Unsigned integer | |
| `is_complete` | Boolean, default `false` | Required for prior days. Valid current-day ledger drafts are eligible. |
| `stems_per_bouquet` | Nullable unsigned integer | Batch conversion snapshot |
| `stem_equivalent_opening_quantity`, `stem_equivalent_spoiled_quantity` | Nullable unsigned integers | Exposure and spoilage in stem units |
| `exclusion_reason` | Nullable string | |
| `source` | Nullable string(40) | Collection provenance |
| `collected_by` | Nullable foreign key to `users.id` | Nulls on user deletion |
| `verified_at` | Nullable timestamp | |
| `created_at`, `updated_at` | Timestamps | |

Unique constraint: `(batch_id, observation_date)`. Index: `(flower_id, observation_date)`.

**Final-schema clarification:** `harvest_date` was originally added to this table but removed by the November 24, 2026 migration. It is not part of the current table.

### `batch_spoilage_predictions`

Stored prediction result for a batch and model input snapshot.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `batch_id` | Foreign key to `inventory_batches.id` | Restricts deletion |
| `as_of_date`, `forecast_end_date` | Dates | Forecast period |
| `opening_quantity` | Unsigned integer | Starting stock |
| `base_unit` | String(20) | |
| `model_version` | String(50) | Algorithm/model version |
| `input_hash` | String(64) | Input snapshot hash |
| `status` | String(30), default `Pending` | Processing status |
| `method` | Nullable string(100) | |
| `predicted_fraction` | Nullable decimal(12,10) | Seven-day compounded batch fraction |
| `predicted_quantity` | Nullable decimal(20,6) | Batch fraction × remaining stock at generation |
| `risk_level` | Nullable string(20) | Risk classification |
| `history_days` | Unsigned integer, default `0` | |
| `message` | Nullable text | Explanation/fallback message |
| `metadata` | Nullable JSON | `daily_rate_forecasts` holds the flower path. `batch_daily_rates` holds the batch week. `age_adjusted` indicates whether age factors were applied. |
| `generated_at` | Nullable date-time | |
| `created_at`, `updated_at` | Timestamps | |

Unique constraint: `(batch_id, as_of_date, model_version, input_hash)`. Index: `(batch_id, as_of_date)`.

### `batch_observation_closing_state`

Singleton operational state for daily observation collection/closing.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Unsigned auto-increment primary key | Migration seeds row `1` |
| `started_on` | Date | |
| `next_date` | Date | |
| `revision` | Unsigned big integer, default `0` | Added by a later migration |
| `created_at`, `updated_at` | Timestamps | |

## 10. Audit

### `audit_events`

Application audit trail. The table intentionally stores sanitized values and historical actor details.

| Column | Type / rule | Notes |
|---|---|---|
| `id` | Primary key | |
| `actor_id` | Nullable foreign key to `users.id` | Restricts user deletion |
| `actor_name` | String(255) | Historical actor name |
| `actor_role` | Nullable string(30) | |
| `module` | String(80) | |
| `action` | String(100) | |
| `record_type` | Nullable string(120) | |
| `record_id` | Nullable string(100) | |
| `record_code` | Nullable string(100) | |
| `result` | Enum: `Success`, `Failed` | |
| `description` | String(1000) | |
| `before_values`, `after_values` | Nullable JSON | Sanitized permitted values only |
| `request_id` | Nullable UUID, indexed | |
| `ip_address` | Nullable IP address | |
| `route_name` | Nullable string(150) | |
| `http_method` | Nullable string(10) | |
| `source` | String(30), default `Application` | |
| `created_at` | Timestamp, defaults to current time | No `updated_at` column |

Indexes: `(created_at, id)`, `(module, created_at)`, `(actor_id, created_at)`, and `(result, created_at)`.

Audit events are historical records. Do not store passwords, session cookies, tokens, or raw request bodies in the JSON snapshots.

## 11. Laravel infrastructure tables

These tables support Laravel framework features rather than FlowerTrack business workflows:

- `password_reset_tokens` — password reset token storage; `email` is the primary key.
- `sessions` — database-backed sessions; `id` is the primary key, with an indexed nullable `user_id` and indexed `last_activity`.
- `cache` and `cache_locks` — database cache and lock storage.
- `jobs`, `job_batches`, and `failed_jobs` — queued job storage and failed-job tracking.

Their exact definitions are maintained by the Laravel framework migrations in the application repository.

## 12. Relationship overview

- `users` 1—0..1 `clients` through unique `clients.user_id`.
- `flowers` 1—0..1 `inventory_unit_settings`.
- `flowers` 1—many `inventory_batches`, `inventory_operations`, `inventory_movements`, and `inventory_reservations`.
- `inventory_operations` 1—many `inventory_movements`; each movement also references one batch and one flower.
- `flowers` 1—0..1 `flower_prices`.
- `clients` 1—many `orders`; each order stores client identity snapshots as well.
- `orders` 1—many `order_items` and `order_histories`; one order has at most one `order_payments`, one `sales_records`, and one `deliveries` row under the unique constraints.
- `deliveries` 1—many `delivery_histories`.
- `order_payments` 1—many `payment_refunds`.
- `orders`, `order_payments`, and `flowers` may be referenced by `finance_operations`.
- `inventory_batches` 1—many `batch_daily_observations` and `batch_spoilage_predictions`.
- `users` may be referenced as actors/assignees/collectors by operational, finance, delivery, and audit records.

## 13. Migration source map

The current schema is assembled from the following migration sequence on application `main`:

| Migration | Schema responsibility |
|---|---|
| `0001_01_01_000000_create_users_table.php` | Users, password reset tokens, sessions |
| `0001_01_01_000001_create_cache_table.php` | Cache tables |
| `0001_01_01_000002_create_jobs_table.php` | Queue tables |
| `2026_11_04_134311_add_account_fields_to_users_table.php` | User role and account-state fields |
| `2026_11_05_114306_create_flowers_table.php` | Flower catalog |
| `2026_11_05_132600_create_inventory_tables.php` | Unit settings, batches, operations, movements, reservations |
| `2026_11_06_141604_create_clients_table.php` | Client profiles |
| `2026_11_06_165440_create_order_tables.php` | Prices, orders, items, histories, payments, sales |
| `2026_11_07_025736_create_delivery_tables.php` | Deliveries and delivery histories |
| `2026_11_07_095917_create_finance_tables.php` | Finance operations and refunds |
| `2026_11_10_132243_create_audit_events_table.php` | Audit events |
| `2026_11_14_144642_create_batch_daily_observations_table.php` | Daily observations and batch storage condition |
| `2026_11_14_150939_create_batch_spoilage_predictions_table.php` | Batch spoilage predictions |
| `2026_11_17_141621_add_collection_provenance_to_batch_daily_observations_table.php` | Observation source, collector, verification timestamp |
| `2026_11_17_143749_create_batch_observation_closing_state_table.php` | Observation closing state |
| `2026_11_17_145930_add_revision_to_batch_observation_closing_state_table.php` | Closing-state revision |
| `2026_11_22_084333_add_spoilage_model_to_flowers_table.php` | Flower spoilage model JSON |
| `2026_11_24_114410_remove_harvest_and_expiry_dates_from_inventory_batches_table.php` | Removes batch harvest/expiry dates |
| `2026_11_24_114411_remove_harvest_date_from_batch_daily_observations_table.php` | Removes observation harvest date |
| `2026_11_26_133330_create_delivery_fee_settings.php` | Delivery fee setting and order fee snapshot |
| `2026_12_12_000001_create_bouquet_stems_table.php` | Bouquet and stem links |
| `2026_12_12_120000_add_bouquet_stem_tracking.php` | Primary stem and conversion snapshots |
| `2026_12_12_130000_allow_shared_component_stems.php` | Replace primary stem uniqueness with a lookup index |

## 14. Keeping this document accurate

When the application schema changes:

1. Review the complete migration sequence on the application's target branch.
2. Update this document to describe the final post-migration schema, not just the newest migration.
3. Record added, changed, and removed columns, constraints, indexes, and relationships.
4. Reconcile related business rules in [Business Logic](BUSINESS_LOGIC.md), module documentation, and setup instructions.
5. Do not mark a database feature as implemented based only on a planned design or an unmerged local migration.

For a live database, confirm the applied migration state and actual table definitions in the target environment. A committed migration describes the intended schema after it runs; it does not prove that every deployment has already run it.
