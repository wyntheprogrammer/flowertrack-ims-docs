# FlowerTrack setup for Windows and XAMPP

1. [Fresh installation with test data](#fresh-installation-with-test-data) — first time setting up FlowerTrack.
2. [Pull the latest version and reload test data](#pull-the-latest-version) — already have FlowerTrack. To keep records, choose [4B](#keep-records).

Use PowerShell. Run commands one at a time and stop if any command fails. [What do the PHP commands do?](PHP_COMMANDS.md)

## Fresh installation with test data

### 1. Prepare your PC

Install [XAMPP](https://www.apachefriends.org/download.html), [Git](https://git-scm.com/install/windows), [PHP 8.3+ (8.x)](https://windows.php.net/download/), [Composer 2](https://getcomposer.org/download/), [Node.js 22.12+ or 24 LTS](https://nodejs.org/en/download), and [Python 3.14 x64](https://www.python.org/downloads/windows/). Check `php -v` because XAMPP may include an older version.

Start **Apache** and **MySQL** in XAMPP. In [phpMyAdmin](http://localhost/phpmyadmin), create an **empty** database named `flowertrack_ims`. If it already contains records, [use Part 2](#update-without-losing-records).

### 2. Download FlowerTrack

```powershell
cd C:\xampp\htdocs
git clone --branch main https://github.com/wyntheprogrammer/flowertrack-ims.git FlowerTrack
cd FlowerTrack
composer install
Copy-Item .env.example .env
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

```powershell
php artisan migrate --seed
php artisan db:seed --class=StemImageSeeder
php artisan spoilage:train
php artisan db:seed --class=FlowerTrackForecastSeeder
php artisan serve
```

<a id="verify-the-presentation"></a>

Keep PowerShell open. Use password `123` for these local test accounts.

| Portal | Login |
|---|---|
| [Admin](http://127.0.0.1:8000/login) | doom@gmail.com |
| [Staff](http://127.0.0.1:8000/login) | stark@gmail.com |
| [Delivery](http://127.0.0.1:8000/login) | parker@gmail.com |
| [Client](http://127.0.0.1:8000/shop/sign-in) | potts@gmail.com |

Check flower photos and Spoilage Prediction. In Reports, select January 1, 2026 through today. Match customer stock-outs to sales and payments by order code. **Fresh setup ends here.**

<a id="update-without-losing-records"></a>

## Pull the latest version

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

### 4A. Fresh reset for presentation

**Choose 4A or 4B, never both.** Start MySQL. Verify `.env` points to your disposable `flowertrack_ims` database and confirm your backup. **This deletes all tables and replaces all records.** [Keep existing records instead](#keep-records).

```powershell
php artisan optimize:clear
if (-not (Test-Path .\public\storage)) { php artisan storage:link }
php artisan migrate:fresh --seed
php artisan db:seed --class=StemImageSeeder
php artisan spoilage:train
php artisan db:seed --class=FlowerTrackForecastSeeder
php artisan serve
```

The fresh seed includes accounts, orders and both payment examples. In **Sales & Payments**, check `GC-240021` and `BT-240022`. No extra payment seeder is needed. **Stop here.**

<a id="keep-records"></a>

### 4B. Keep existing records after steps 1–3

Confirm `.env` points to your existing database and MySQL is running. **Do not run `migrate:fresh` on data you want to keep.**

```powershell
php artisan migrate:status
php artisan migrate
php artisan optimize:clear
if (-not (Test-Path .\public\storage)) { php artisan storage:link }
php artisan spoilage:train
php artisan serve
```

[Sign in](http://127.0.0.1:8000/login) with your existing account. Check a previous order, a stock balance and a photo. Open **Spoilage Prediction** to refresh forecasts.

**Older presentation database only:** If the two payment examples are missing, run this once in another terminal. It adds delivered orders, sales and stock-outs. Skip it on a live shop database.

```powershell
php artisan db:seed --class=DeliveryPaymentSeeder
```
