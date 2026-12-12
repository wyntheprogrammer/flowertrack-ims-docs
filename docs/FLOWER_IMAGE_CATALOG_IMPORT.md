# Flower Image Catalog Import

**Status:** Implementation prepared on the application feature branch; local database import and browser verification remain to be run.  
**Last updated:** 2026-12-12

## Dataset

Use the adjusted archive:

`FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip`

It contains 694 JPEG images and `FlowerTrack-Catalog-Manifest.csv`. Every manifest row is a `Bouquet`. The 31 images originally classified as arrangements were normalized to `Mixed Flowers`. Category totals:

| Category | Images |
|---|---:|
| Mixed Flowers | 497 |
| Roses | 126 |
| Lilies | 24 |
| Tulips | 13 |
| Sunflowers | 11 |
| Gerberas | 11 |
| Orchids | 6 |
| Fillers | 3 |
| Chrysanthemums | 2 |
| Hydrangeas | 1 |
| **Total** | **694** |

The archive is a local import asset and is intentionally not committed to Git because it is approximately 160 MB.

## Import behavior

The command supports two modes:

- **Normal import:** Matches by normalized product name and category. A unique match receives the catalog image and category while retaining its code, product type, minimum stock, description, status, price and inventory. A missing match creates an Active `Bouquet` product.
- **Full catalog replacement (`--replace-existing`):** Imports the 694 products as Bouquets, using the adjusted archive as the source of truth. Products previously imported into `flowers/catalog/` are re-matched so reruns do not create duplicates. New rows are initially Inactive. Once every image is imported successfully with no missing, ambiguous or failed items, the command activates the new catalog and replaces old catalog records:
  - Legacy products with no order, inventory, reservation, movement, batch-observation, or finance-operation references are deleted, along with their old selling-price and unit-setting rows.
  - Legacy products referenced by historical transactions or inventory ledgers are retained as Inactive. Their records are not deleted because FlowerTrack uses restrictive foreign keys and preserves immutable transaction/inventory history.
  - Existing imported catalog products not present in the current archive are treated as legacy products under the same rule.
- If the import is incomplete, the replacement is not finalized. Existing catalog products remain available; new rows remain Inactive. Rerun the same replacement command after resolving the reported issue.

### Sample selling prices and opening inventory

In replacement mode, missing selling prices and opening inventory are populated with illustrative demo values:

| Category | Sample price per Bouquet |
|---|---:|
| Roses | ₱650.00 |
| Mixed Flowers | ₱900.00 |
| Lilies | ₱750.00 |
| Tulips | ₱700.00 |
| Sunflowers | ₱600.00 |
| Gerberas | ₱600.00 |
| Orchids | ₱1,000.00 |
| Fillers | ₱450.00 |
| Chrysanthemums | ₱700.00 |
| Hydrangeas | ₱800.00 |
| Others | ₱650.00 |

Each new catalog product receives **10 Bouquets** of sample opening stock, recorded as a real inventory batch and Stock-In ledger operation. New products use a minimum-stock threshold of 3. Existing prices and stock on previously imported catalog products are not overwritten; missing values are added only.

**These are synthetic starting values, not verified supplier costs or recommended retail prices.** Review and replace them with actual business prices and physically counted stock before accepting customer orders. The import does not create sales, orders, payments, or customer transactions.

The catalog's public images use `storage/app/public/flowers/catalog` and the existing public storage disk. The Supplier table and Client product-card/detail views already render `image_path`; Client catalog categories are loaded dynamically from active database products.

## Commands

First confirm that PHP's ZIP extension is enabled and that the local `.env` points to the intended FlowerTrack database. Back up the local database before the first real import.

Preview the replacement without database or storage changes:

```powershell
php artisan flowers:import-catalog "C:\path\to\FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip" --dry-run --replace-existing
```

Review the counts. On the first run, the preview should report 694 products to create, zero missing images, zero ambiguous matches and zero failures. It also reports how many existing products can be deleted and how many must be retained for historical references.

Then run the actual replacement:

```powershell
php artisan flowers:import-catalog "C:\path\to\FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip" --replace-existing
php artisan storage:link
```

Replace the archive path with its actual location. Do not use `migrate:fresh` for this task.

## Verification

1. Confirm the command summary reports 694 processed manifest images, with no missing images, ambiguous matches, or failures.
2. In replacement mode, check that all 694 catalog rows have `product_type = 'Bouquet'`, `status = 'Active'`, a non-null `image_path`, a selling-price row, and an opening stock batch with 10 Bouquets for newly created products.
3. Confirm unreferenced legacy products were deleted, while products with historical order/inventory references remain `Inactive` and their linked history is intact.
4. Open Supplier → Flower Management and confirm image thumbnails appear.
5. Open the Client catalog and a product detail page and confirm the imported image appears.
6. Confirm products without configured selling prices or stock remain accurately shown as unavailable/out of stock; do not invent prices or quantities.

## Implementation files

- `app/Console/Commands/ImportFlowerImageCatalog.php`
- `bootstrap/app.php` — command discovery
- `app/Http/Requests/StoreFlowerRequest.php`
- `app/Http/Requests/UpdateFlowerRequest.php`
- `resources/views/supplier/flowers.blade.php` — new categories

Local import and visual checks must be completed before this feature is marked fully verified.
