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

- **Normal import:** Matches by normalized product name **and** category. A unique match receives the catalog image and category while retaining its code, product type, minimum stock, description, status, price and inventory. A missing match creates an Active `Bouquet` with minimum stock 1 and a generated description/code. Ambiguous matches are skipped.
- **Safe catalog replacement (`--replace-existing`):** Re-matches only products previously imported into `flowers/catalog/`, allowing repeat runs without duplicate catalog rows. New catalog rows are initially Inactive. Only after every manifest image has been stored successfully and there are no missing, ambiguous or failed items does the command atomically mark all existing flower products Inactive and activate the products represented by the 694-image archive. Legacy rows are retained, not deleted, so restrictive foreign-key relationships and historical order/inventory records remain intact.
- In replacement mode, a failed or incomplete import does **not** retire existing products or activate the incomplete catalog. Newly inserted rows remain Inactive and can be reconciled by rerunning the same replacement command.
- No selling price, inventory batch, stock movement, or reservation is created. Set prices through Sales and Payment Management and receive stock through Inventory Management.
- All newly created catalog products use product type `Bouquet`. Existing historical product types and linked records are not rewritten.

The catalog's public images use `storage/app/public/flowers/catalog` and the existing public storage disk. The Supplier table and Client product-card/detail views already render `image_path`; Client catalog categories are loaded dynamically from active database products.

## Commands

First confirm that PHP's ZIP extension is enabled and that the local `.env` points to the intended FlowerTrack database. Back up the local database before the first real import.

Preview the full replacement without database or storage changes:

```powershell
php artisan flowers:import-catalog "C:\path\to\FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip" --dry-run --replace-existing
```

Review the counts. On the first run, the preview should report 694 catalog products to create, zero missing images, zero ambiguous matches and zero failures. It also reports how many currently Active products would be retired after a successful import.

Then run the actual replacement:

```powershell
php artisan flowers:import-catalog "C:\path\to\FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip" --replace-existing
php artisan storage:link
```

Replace the archive path with its actual location. Do not use `migrate:fresh` for this task.

## Verification

1. Confirm the command summary reports 694 processed manifest images, with no missing images, ambiguous matches, or failures.
2. In replacement mode, check that all 694 catalog rows have `product_type = 'Bouquet'`, `status = 'Active'`, and a non-null `image_path`; newly created rows have `minimum_stock = 1`.
3. Confirm the previous products are retained with `status = 'Inactive'` and their historical price, inventory and order relationships remain intact.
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
