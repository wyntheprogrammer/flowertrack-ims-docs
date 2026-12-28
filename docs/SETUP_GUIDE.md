# FlowerTrack setup for Windows and XAMPP

1. [Fresh installation with test data](#fresh-installation-with-test-data) — first time setting up FlowerTrack.
2. [Pull the latest version and reload test data](#pull-the-latest-version) — already have FlowerTrack.

Use PowerShell in the **application** folder, not the docs folder. Run commands one at a time and stop if any command fails. [What do the PHP commands do?](PHP_COMMANDS.md)

## Fresh installation with test data

### 1. Prepare your PC

Install [XAMPP](https://www.apachefriends.org/download.html), [Git](https://git-scm.com/install/windows), [PHP 8.3+ (8.x)](https://windows.php.net/download/), [Composer 2](https://getcomposer.org/download/), [Node.js 22.12+ or 24 LTS](https://nodejs.org/en/download), and [Python 3.14 x64](https://www.python.org/downloads/windows/). Check `php -v` because XAMPP may include an older version.

Start **Apache** and **MySQL** in XAMPP. In [phpMyAdmin](http://localhost/phpmyadmin), create an **empty** database named `flowertrack_ims`. Only use a disposable presentation database.

### 2. Download FlowerTrack

```powershell
cd C:\xampp\htdocs
git clone --branch main https://github.com/wyntheprogrammer/flowertrack-ims.git FlowerTrack
cd FlowerTrack
Copy-Item .env.example .env
composer install
composer check-platform-reqs
```

### 3. Connect the database

Edit these lines in `.env`. Use your MySQL port, username and password. Leave the password blank only if your local account has none.

```dotenv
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

```powershell
php artisan key:generate
php artisan config:clear
php artisan storage:link
```

<a id="spoilage-python-setup-and-device-transfer--2026-11-15"></a>

### 4. Build the interface and set up Python

```powershell
npm.cmd ci
npm.cmd run build
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 5. Load test data and start FlowerTrack

Wait for training to finish. If any stem fails, fix the error before generating forecasts.

```powershell
php artisan migrate --seed
php artisan db:seed --class=StemImageSeeder
php artisan spoilage:train
php artisan db:seed --class=FlowerTrackForecastSeeder
php artisan serve
```

### Verify the presentation

Keep PowerShell open. Use password `123` for these local test accounts.

| Portal | Login |
|---|---|
| [Admin](http://127.0.0.1:8000/login) | doom@gmail.com |
| [Staff](http://127.0.0.1:8000/login) | stark@gmail.com |
| [Delivery](http://127.0.0.1:8000/login) | parker@gmail.com |
| [Client · GCash](http://127.0.0.1:8000/shop/sign-in) | potts@gmail.com |
| [Client · Bank Transfer](http://127.0.0.1:8000/shop/sign-in) | rogers@gmail.com |

- **Catalog and prediction** — Check 195 bouquets, 25 stems, their photos and batch forecasts.
- **Sales & Payments** — Find pending GCash `GC-240021` (₱1,385) and Bank Transfer `BT-240022` (₱2,580). Open Confirm Payment to inspect both photos. Close without confirming to keep the example pending.
- **Delivery and client portals** — Use [Assigned Deliveries](http://127.0.0.1:8000/delivery/deliveries) or [My Orders](http://127.0.0.1:8000/shop/orders). Open the matching order to enlarge each proof.
- **Reports** — Select January 1, 2026 through today. Match sales, customer stock-outs and payments by order code.

**Fresh setup ends here.**

## Pull the latest version

Follow all four steps after each update. **This workflow erases the presentation database and loads fresh test data.**

### 1. Back up your current version

Stop the server with Ctrl+C. Export the database in phpMyAdmin and copy `.env` and `storage/app` outside the project. Keep your existing `APP_KEY`.

```powershell
cd C:\xampp\htdocs\FlowerTrack
git remote -v
git branch --show-current
git status --short
```

Confirm that `origin` points to `wyntheprogrammer/flowertrack-ims`. If files are listed, save your changes before switching branches. If this is a ZIP copy without Git, keep the old folder and clone into a separate folder. Restore your original `.env` and `storage/app` there, then start at step 3.

### 2. Pull main

```powershell
git switch main
git pull --ff-only origin main
```

If the pull fails, stop and resolve the Git issue. Do not force a reset.

### 3. Update dependencies

```powershell
composer install
php artisan config:clear
npm.cmd ci
npm.cmd run build
if (-not (Test-Path .\.venv\Scripts\python.exe)) { py -3.14 -m venv .venv }
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. Reset presentation data after every pull

Start MySQL. Check `APP_ENV=local`, `DB_CONNECTION=mysql` and `DB_DATABASE=flowertrack_ims` in `.env`. Confirm your backup. **The next reset drops all tables in the selected database.**

```powershell
if (-not (Test-Path .\public\storage)) { php artisan storage:link }
php artisan migrate:fresh --seed
php artisan optimize:clear
php artisan db:seed --class=StemImageSeeder
php artisan spoilage:train
php artisan db:seed --class=FlowerTrackForecastSeeder
php artisan serve
```

The reset includes accounts, orders and payment examples. No extra payment seeder is needed. [Check the logins and proofs](#verify-the-presentation).

### Quick fixes

- **Old interface** — Confirm the build succeeded and press Ctrl+F5.
- **Python not found** — Check `.venv\Scripts\python.exe`. Remove an outdated `SPOILAGE_PYTHON_BINARY` override from `.env` and run `php artisan config:clear`.
- **Training skipped** — Unchanged stems can reuse their saved models.
