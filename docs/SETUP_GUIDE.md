# FlowerTrack IMS on Windows and XAMPP

Updated December 28, 2026 for the application’s `main` branch. Run PowerShell commands from the folder containing `artisan`. Stop and resolve any error before continuing.

| Situation | Start here |
|---|---|
| FlowerTrack already works on this computer | [Update without losing records](#update-without-losing-records) |
| New computer or fresh checkout | [Install the tools](#install-the-tools) |
| Move an existing database to another PC | Install dependencies, then follow [Restore existing records](#restore-existing-records) |
| Replace a disposable presentation database | [Reset a disposable database](#reset-a-disposable-database) |

## Update without losing records

Already have FlowerTrack on this PC? Follow [setup.md — pull an older installation forward](setup.md). It covers local edits and feature branches, backups, dependencies, pending migrations, image links, model changes and verification. Use the [short UI update](setup.md#when-only-the-interface-changed) only for frontend-only changes.

**Keep your data by default.** A pull updates files. It does not rerun seeders, change existing accounts or replace old simulated history. Never run the empty-database or reset instructions on a database you intend to keep.

## Install the tools

Use Windows x64 with [Git](https://git-scm.com/install/windows), [XAMPP](https://www.apachefriends.org/download.html) for MariaDB, [PHP](https://windows.php.net/download/) 8.3 or newer in the 8.x series, [Composer 2](https://getcomposer.org/download/), [Node.js](https://nodejs.org/en/download) 22.12+ or 24 LTS with npm, and [Python](https://www.python.org/downloads/windows/) 3.14 x64 with the Windows launcher.

Start **MySQL** in XAMPP. Start Apache too if using phpMyAdmin. Artisan serves the website separately. Check the PHP executable before installing Composer. If XAMPP bundles an older PHP, select a compatible standalone CLI installation for Composer and put that PHP first on PATH. Reopen PowerShell after changing PATH.

```powershell
where.exe php
php -v
php --ini
php -m
composer --version
git --version
node -v
npm.cmd -v
py -3.14 -V
```

Enable missing modules in the loaded CLI php.ini. Check especially pdo_mysql, fileinfo, mbstring, openssl, curl, XML and zip. Install pdo_sqlite for isolated tests. Python forecasting requires PHP process execution. For the full demo, allow adequate PHP memory. The Reports screen exceeded 128 MB in a local test. If necessary, set `memory_limit = 512M` in the loaded php.ini and restart Artisan.

## Clone and configure

Clone the application, not the documentation repository. Use an empty target folder.

```powershell
cd C:\xampp\htdocs
git clone --branch main https://github.com/wyntheprogrammer/flowertrack-ims.git FlowerTrack
cd FlowerTrack
Copy-Item .env.example .env
composer install
composer check-platform-reqs
```

Create an empty `flowertrack_ims` database in phpMyAdmin. In `.env`, check the following settings. Use your actual MariaDB credentials and port. The blank password shown applies only to a local installation configured that way.

```dotenv
APP_NAME=FlowerTrack
APP_ENV=local
APP_URL=http://127.0.0.1:8000
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=flowertrack_ims
DB_USERNAME=root
DB_PASSWORD=
MAIL_MAILER=log
```

For a **new** installation with a blank APP_KEY, run `php artisan key:generate`. When restoring a prior installation, preserve its key instead. Never commit the key or .env.

```powershell
php artisan config:clear
npm.cmd ci
npm.cmd run build
php artisan storage:link
```

The storage link maps public/storage to storage/app/public. If Windows denies symlink creation, enable Developer Mode or run the link command in an elevated terminal. If a valid link already exists, keep it.

<a id="spoilage-python-setup-and-device-transfer--2026-11-15"></a>
## Python setup for every device

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -c "import numpy, pandas, scipy, statsmodels; print(statsmodels.__version__)"
.\.venv\Scripts\python.exe scripts\spoilage\training_capacity.py
```

The last command prints CPU and available memory. Laravel defaults to the project’s .venv on Windows. Activation is optional. Remove an obsolete `SPOILAGE_PYTHON_BINARY` override or point it to the correct interpreter using forward slashes, then clear configuration. Rebuild the environment on each device from the committed pins. Never copy .venv, vendor or node_modules between computers.

## First presentation on an empty database

Check the database name and make sure it is empty. Use **one** database path only. For existing data use the restore path below.

```powershell
php artisan migrate --seed
php artisan db:seed --class=StemImageSeeder
php artisan spoilage:train
php artisan db:seed --class=FlowerTrackForecastSeeder
php artisan serve
```

Wait for each command to finish. Check training failures before seeding forecasts. Keep the server terminal open. Open the printed address, normally [staff login](http://127.0.0.1:8000/login) or [client sign-in](http://127.0.0.1:8000/shop/sign-in). The storefront starts at [/shop](http://127.0.0.1:8000/shop). A built frontend needs no separate Vite server.

## Presentation accounts and photos

| Command or class | Effect |
|---|---|
| DatabaseSeeder via migrate --seed | Calls `Database\Seeders\FlowerTrack` from `database/seeders/FlowerTrack.php`. Creates 195 finished bouquets, 25 stems, monthly batches per product from January 2026, daily observations, transactions and presentation accounts. Includes bouquet photos. |
| PresentationAccountSeeder | Updates recognized older local presentation accounts and adds the extra staff, delivery and client profiles. Already included in the current default setup. |
| StemImageSeeder | Adds matching stem photos to missing slots and restores missing presentation image files. Keeps custom photos. |
| spoilage:train | Checks past days, includes eligible live data, trains changed stems and stores the selected ARIMA order and any supported batch age profile. |
| FlowerTrackForecastSeeder | Uses the seeded admin to calculate or reuse predictions for open batches. It does not create inventory or train the models. |

Only for a previously seeded local presentation that needs account or image updates, run the applicable commands below. Sign out before changing account emails.

```powershell
php artisan db:seed --class=PresentationAccountSeeder
php artisan db:seed --class=StemImageSeeder
```

Fresh presentation accounts use password `123`. Existing passwords are preserved by the profile upgrade. These Gmail-style strings are login identifiers only. Keep mail on the log driver and never send messages to these addresses. Keep this demo local.

| Role | Example login | Portal |
|---|---|---|
| Admin | doom@gmail.com | /login |
| Staff | stark@gmail.com | /login |
| Delivery | parker@gmail.com or sam@gmail.com | /login |
| Client | potts@gmail.com | /shop/sign-in |

The optional image command copies matching files from `database/data/stems` to `storage/app/public/flowers/demo-stems`. No ZIP download is required. If the database is already seeded and only stem photos are missing, run just `php artisan db:seed --class=StemImageSeeder` and check the storage link.

Check User Management for 1 administrator, 10 staff and 2 delivery users. Client Management has 10 clients including inactive Loki. See `config/presentation.php` for all identities. Check both product types for photos, then open Spoilage Prediction and wait for the check to finish. Review [daily observations](DAILY_OBSERVATIONS.md) for forecast timing.

## Restore existing records

Back up the original database, application key and storage files securely. Import the database backup into an empty target database, restore the matching storage/app files and key, and use the target device’s database credentials. Run `php artisan config:clear`, verify `php artisan migrate:status`, apply pending migrations with `php artisan migrate` and verify the storage link. Start with `php artisan serve`. Do not seed presentation data over a working database.

## Reset a disposable database

**This deletes every table in the configured database.** Only use this on a disposable local demonstration after verifying the database name, host and port and saving a backup. The presentation seeder expects `flowertrack_ims` locally. If that name holds real records, use a separate isolated database server or local instance for the demo.

Complete [upgrade steps 1–3](setup.md) or the installation and Python setup first. Stop any running server or training process, start MariaDB and verify the storage link. Then run this block once.

```powershell
php artisan config:clear
php artisan migrate:fresh --seed
php artisan optimize:clear
php artisan db:seed --class=StemImageSeeder
php artisan spoilage:train
php artisan db:seed --class=FlowerTrackForecastSeeder
php artisan serve
```

The default seed already calls `FlowerTrack`. Running the same seeder again on a recognized presentation restores missing bouquet photos and runs the profile upgrade. It does not rebuild the daily history. Use the [demo checks](#verify-the-presentation) after training and forecast generation.

## Verify the presentation

1. Sign in as the demo admin and check that both bouquets and stems display photos.
2. Open Spoilage Prediction and wait for the flower popup to close. Check the risk levels and open a batch to see the forecast method.
3. To demonstrate receipt age, use Inventory → Stock-In and add a new 1,000-stem batch of the same variety with today's receipt date. Return to Spoilage Prediction and search for the variety. Compare the two batch codes and exact estimates.

The following results came from a December 28, 2026 test with synthetic monthly receipts. The test added 1,000 stems of each listed variety and refreshed all eight stem batches together.

| Variety | December 1 batch after stock-in | December 28 batch |
|---|---|---|
| Purple Tulip | Low · 4.15% | Low · 0.39% |
| Orange Tulip | Medium · 11.54% | Low · 1.02% |
| White Tulip | High · 33.36% | Low · 3.49% |
| Purple Orchid | Critical · 58.21% | Low · 5.84% |

The seeder varies simulated losses by age and variety. It never assigns a risk label. Dates, stock movements and available history affect these values. A new receipt can still have elevated risk. See [how batch risk works](BUSINESS_LOGIC.md#batch-age).

## Troubleshooting

- **Presentation seeding requires a freshly migrated database.** Stop and check the target. The seeder refuses to mix its data with an unrecognized populated database. Preserve the original and use a separate local instance for the demo.
- **Vite manifest missing or stale.** Run `npm.cmd ci` and `npm.cmd run build`. If using `npm.cmd run dev`, keep that terminal open.
- **Session table missing.** Verify DB settings, clear cached config and finish migrations before opening the app.
- **One training worker.** The limit depends on available RAM and CPU. One worker can be normal. Leave the terminal running. Avoid starting a second training run on the page at the same time.
- **Training skipped.** Unchanged eligible inputs can reuse a saved model. Only use `php artisan spoilage:train --force` for deliberate retraining. Run `php artisan spoilage:close-days --preview` to inspect pending dates.
- **Images missing.** Check public/storage, permissions, the public disk and APP_URL. For a recognized 195 presentation, rerunning `php artisan db:seed --class=FlowerTrack` restores missing bouquet files and runs the profile upgrade. Run StemImageSeeder separately for stems.
- **Daily startup.** Start MariaDB and run `php artisan serve`. There is no need to reset the database each day.
