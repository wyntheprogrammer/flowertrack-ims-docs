# Update an older FlowerTrack installation

Windows PowerShell · December 28, 2026 · [Application revision fa8d76c](https://github.com/wyntheprogrammer/flowertrack-ims/tree/fa8d76c3e99a95d217b0f691c15958e55b54e939)

| Goal | Follow |
|---|---|
| Pull the latest code and keep orders, inventory and logins | Steps 1–5 below |
| Install on a new PC | [First installation](SETUP_GUIDE.md#install-the-tools) |
| Move the existing database to another PC | [Restore existing records](SETUP_GUIDE.md#restore-existing-records) |
| Replace old synthetic history with the latest presentation data | Steps 1–3, then [disposable demo reset](SETUP_GUIDE.md#reset-a-disposable-database) |

**A normal update keeps the existing database.** Never use `migrate:fresh` to fix a failed pull or migration. Stop at the first failed command.

## 1. Check the application folder and back up

Stop Artisan and Vite with Ctrl+C and let any training finish. Keep MariaDB running in XAMPP. Use the repository containing `artisan`.

```powershell
cd C:\xampp\htdocs\FlowerTrack
git remote -v
git branch --show-current
git status --short
git rev-parse HEAD
```

- Confirm that `origin` points to `wyntheprogrammer/flowertrack-ims`. Record the commit ID for recovery. The docs checkout is separate.
- Export the current database in phpMyAdmin. Save the SQL export, the existing `.env` including `APP_KEY`, and `storage\app` outside the project. Keep both public photos and private delivery proofs.
- If Git lists changes, save your work first. Review untracked files too. Never commit credentials or discard a local copy of an older seeder just to make the pull succeed.

## 2. Pull main safely

If you are on a feature branch, save the work on that branch first. Switch to `main` only after the working tree is clean. Switching branches does not merge your local work.

```powershell
git switch main
git pull --ff-only origin main
git status --short
git log -1 --oneline
```

If Git reports divergent history, stop and inspect `git log --oneline --left-right main...origin/main`. Preserve both histories and reconcile the commits before updating the database. If an untracked file would be overwritten, back it up outside the checkout and compare it with the incoming version. Do not force-reset the checkout.

## 3. Refresh dependencies and build

For an older or unknown version, use the committed lockfiles. Keep the existing environment settings and key. Check [tool versions](SETUP_GUIDE.md#install-the-tools) and compare any new settings in `.env.example` with your own `.env`.

```powershell
composer install
composer check-platform-reqs
php artisan config:clear
npm.cmd ci
npm.cmd run build
```

Composer install also rebuilds autoloading for the renamed `Database\Seeders\FlowerTrack` class. If the project has no working `.venv`, follow [Python setup](SETUP_GUIDE.md#python-setup-for-every-device). Otherwise refresh the existing environment.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe scripts\spoilage\training_capacity.py
```

## 4. Keep the current database

Verify the connection, host, port and database in `.env`. Review pending migrations before applying them. Older releases may still have harvest and expiry fields that later migrations remove. Preserve those values in the backup if needed.

```powershell
php artisan migrate:status
php artisan migrate --pretend
```

If the expected database appears empty or the migration history is missing, recheck the connection and backup before continuing. Once the target and pending changes are correct, run the following.

```powershell
php artisan migrate
php artisan migrate:status
php artisan optimize:clear
if (-not (Test-Path .\public\storage)) { php artisan storage:link }
```

Do not append `--seed`. For installations older than December 12, check existing bouquet-to-stem links and receipt conversion counts. The migrations add nullable fields and allow shared stems. They cannot reconstruct missing historical conversion counts. Unlinked or unsupported batches can be excluded from forecasts.

## 5. Recheck predictions and verify the update

For an upgrade from the old forecasting engine, run training once. It reconciles past days and skips unchanged models. A one-time retrain of multiple stems is expected when the engine changes.

```powershell
php artisan spoilage:train
php artisan serve
```

Open [staff login](http://127.0.0.1:8000/login) using your existing account. Refresh with Ctrl+F5. Check a known order, batch balance and photo. Open **Spoilage Prediction** and leave the page open until the flower popup closes. The page checks for changed stems and generates or reuses batch forecasts. Training alone does not save refreshed batch forecasts. Check a batch under **View → Forecast method** and compare the Dashboard alerts.

**Older presentation only.** See [account and image upgrades](SETUP_GUIDE.md#presentation-accounts-and-photos) for optional photo or profile updates. A pull does not replace old synthetic loss rates. The forecast seeder requires a recognized local presentation database. A working shop database should use the prediction page.

## When only the interface changed

After the backup and pull above, if the update contains only Blade, CSS or JavaScript changes and no dependency, migration or forecasting changes, use the shorter path with dependencies already installed.

```powershell
npm.cmd run build
php artisan optimize:clear
php artisan serve
```

No reseed or retraining is needed for that case. If an update fails, preserve the error and check the latest Laravel log. Returning to an earlier Git commit alone does not undo database migrations. Restore a matching backup and application revision in a separate recovery copy if necessary.
