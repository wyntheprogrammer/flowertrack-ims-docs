# PHP and Artisan command reference

Open PowerShell in the FlowerTrack application folder containing `artisan`. Use the [Setup Guide](SETUP_GUIDE.md) for the correct sequence. This is a lookup list. **Do not run every command in order.**

`php` runs PHP. `artisan` is Laravel’s command-line script. In `php artisan serve --port=8001`, `serve` starts the development server and the optional flag changes its port.

## Everyday commands

| Command | When to use it |
|---|---|
| `php -v` | Check the PHP version PowerShell uses. |
| `php --ini` | Locate the active PHP configuration file. |
| `php -m` | List enabled PHP extensions when troubleshooting missing drivers. |
| `php artisan serve` | Start the local web server. Open the URL printed in the terminal. Stop it with Ctrl+C. Start MariaDB separately. |
| `php artisan list` | Find commands installed in this project. |
| `php artisan help spoilage:train` | Read available arguments and options without starting training. |
| `php artisan route:list` | Check URLs, request methods and route names. |
| `php artisan config:clear` | Reload .env settings on the next request by removing cached configuration. |
| `php artisan optimize:clear` | Clear Laravel optimization files and the default application cache after updates. |
| `php artisan storage:link` | Create the public storage link when it is missing. This does not generate photos. |
| `php artisan key:generate` | Set the application encryption key on a new installation. Keep the original key when restoring a system. |

## Database and presentation

| Command | What it does |
|---|---|
| `php artisan migrate:status` | Show applied and pending migrations. |
| `php artisan migrate --pretend` | Preview SQL for pending migrations. Still review the migration files and back up first. |
| `php artisan migrate` | Apply pending schema changes to the configured database. The presentation reset uses the separate fresh command below. |
| `php artisan db:seed` | Run DatabaseSeeder, which calls FlowerTrack. Use on a prepared empty demo database. Running again on recognized demo data keeps existing transactions. |
| `php artisan db:seed --class=StemImageSeeder` | Install stem photos for the presentation catalog. |
| `php artisan db:seed --class=PresentationAccountSeeder` | Update supported demo profiles and add missing presentation accounts. |
| `php artisan migrate:fresh --seed` | **Drops all tables**, rebuilds the schema and seeds a new presentation. Only for a disposable demo database. |

### Repair commands for older presentation data

Skip both after a fresh seed.

| Command | What it changes |
|---|---|
| `php artisan db:seed --class=DeliveryPaymentSeeder` | Adds missing delivered orders for GC-240021 and BT-240022 using the order and payment services. This consumes stock and creates sales. Existing references are skipped. |
| `php artisan db:seed --class=PaymentProofSeeder` | Replaces only matching original receipt files. It cannot add missing orders or restore deleted images. |

`DatabaseSeeder` calls `FlowerTrack`, which also runs `PresentationAccountSeeder`. Run `StemImageSeeder` separately as shown in the [Setup Guide](SETUP_GUIDE.md).

## Spoilage prediction

| Command | What it does |
|---|---|
| `php artisan spoilage:close-days --preview` | Inspect completed days awaiting collection without saving them. |
| `php artisan help spoilage:collect-observations` | Review manual observation recovery options before choosing dates. |
| `php artisan spoilage:train` | Train eligible stems with changed history. Unchanged models can be skipped. |
| `php artisan spoilage:train --force` | Request retraining even for unchanged inputs. This can take several minutes. |
| `php artisan db:seed --class=FlowerTrackForecastSeeder` | Generate batch forecasts after training on a recognized local demo database. |

Training runs in the current terminal. To use FlowerTrack while it runs, keep the server open and run training in a second terminal. For regular use, opening Spoilage Prediction checks changed stems and refreshes forecasts.
