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

Run the `flowers:import-catalog` Artisan command from the application root.

- Matching uses normalized product name **and** category (case, accents, punctuation and repeated whitespace are normalized).
- A single match receives the dataset image and category. Its code, product type, minimum stock, description, status, selling price and inventory are preserved.
- If no matching product exists, create an Active `Bouquet` product with minimum stock 1 and a generated descriptive sentence. The product code is generated using the existing `FLW-{id}` convention.
- Multiple database records with the same normalized name/category are ambiguous; the importer skips them for manual review instead of guessing or creating a duplicate.
- Existing images on matched products are replaced by the catalog image.
- No selling price, inventory batch, stock movement, or reservation is created. Set prices through Sales and Payment Management and receive stock through Inventory Management.
- Existing product type is not changed because FlowerTrack treats it as immutable after creation. All newly created products are `Bouquet`.

The catalog's public images use `storage/app/public/flowers/catalog` and the existing public storage disk. The Supplier table and Client product-card/detail views already render `image_path`; Client catalog categories are loaded dynamically from active database products.

## Commands

First confirm that PHP's ZIP extension is enabled and that the local `.env` points to the intended FlowerTrack database.

Preview without database or storage changes:

```powershell
php artisan flowers:import-catalog "C:\path\to\FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip" --dry-run
```

Review the match/create/ambiguous counts. Then run the actual import:

```powershell
php artisan flowers:import-catalog "C:\path\to\FlowerTrack-Catalog-Bouquet-Mixed-Adjusted.zip"
php artisan storage:link
```

Replace the archive path with the actual location. Do not use `migrate:fresh` for this task. Back up the local database before the first real import.

## Verification

1. Confirm the command summary reports 694 processed manifest images, with no missing images, ambiguous matches, or failures.
2. Check that newly created rows have `product_type = 'Bouquet'`, `minimum_stock = 1`, `status = 'Active'`, and a non-null `image_path`.
3. Check that matched products retained their code, type, stock threshold, description, status, price and inventory.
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
