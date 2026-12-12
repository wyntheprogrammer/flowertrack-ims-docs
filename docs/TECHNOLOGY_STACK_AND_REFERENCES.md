# Technology Stack and Reference Repositories

**Last updated:** 2026-12-12

This document records the requested repositories as learning/reference resources. Listing a repository does **not** mean its code or package is automatically part of FlowerTrack IMS.

## Classification

- **Core direction:** planned technology for the application.
- **Reference:** source code, documentation, examples, or learning material.
- **Optional candidate:** may be evaluated if a real requirement needs it.
- **Alternative:** not planned for simultaneous use with the selected core technology.

## Core technology direction

| Technology | Planned use | Status |
|---|---|---|
| Laravel | Main PHP web framework | Implemented; application requires `laravel/framework` `^13.17`; `composer.lock` currently resolves `v13.39.0` |
| PHP | Server-side language | Implemented; application requires PHP `^8.3`; owner-confirmed local XAMPP PHP is 8.3.36 |
| MariaDB / MySQL-compatible SQL | Relational database | Implemented; owner-confirmed local XAMPP database is MariaDB 10.11.16. Describe the local server as MariaDB, not Oracle MySQL. |
| HTML | Page structure | Core |
| JavaScript | Browser interactions | Core |
| Bootstrap 5 | Main UI component framework | Implemented; `bootstrap` `^5.3.8` is imported by the Vite CSS entry |
| Flexbox | Layout and alignment | Core styling technique |
| Custom CSS | Colors, typography, sizing, spacing, visual refinement | Core styling technique |
| Vite | Frontend asset bundling | Implemented; Laravel Vite plugin and Vite are used for CSS/JavaScript assets |
| DataTables | Searchable and paginated data tables | Implemented with the Bootstrap 5 integration |
| ExcelJS | Spreadsheet report export | Implemented |
| jsPDF and jsPDF-AutoTable | PDF report export | Implemented |
| Python | Spoilage forecasting and model training | Implemented; Laravel invokes project-local Python scripts through Symfony Process. ARIMA forecasting uses NumPy, pandas, and statsmodels; pinned dependencies are in `requirements.txt`. |

## Local development setup

The initial Windows development environment is installed, the Laravel starter page has been verified locally, and the Laravel starter project has been pushed to the public application repository.

| Tool | Current setup |
|---|---|
| XAMPP | Installed in `C:\xampp`; local dashboard/phpMyAdmin accessible |
| Apache | XAMPP Apache available; ports 80 and 443 had to be freed from an existing Apache process |
| Database server | XAMPP MariaDB 10.11.16; port 3306 initially conflicted with an existing MySQL process |
| PHP | 8.3.36 at `C:\xampp\php\php.exe` |
| Composer | 2.11.1 |
| PHP ZIP | Enabled in XAMPP's `php.ini` |
| Laravel | 13.11.0 installed in `C:\xampp\htdocs\FlowerTrack` |
| Visual Studio Code | Installed; FlowerTrack project opened with `code .` |
| Node.js | Owner-confirmed local version at the time of setup: 26.13.0; verify locally before relying on it as current. |
| npm | Owner-confirmed local version at the time of setup: 11.20.0; verify locally before relying on it as current. |
| Git | 2.52.0.windows.1; verified with `git --version`; global identity configured as `wyn` / `wyntheprogrammer@gmail.com` |
| Application repository | [`wyntheprogrammer/flowertrack-ims`](https://github.com/wyntheprogrammer/flowertrack-ims), public; branch `main` | Initial commit `ca10822` pushed; local branch tracks `origin/main` |
| Local Laravel URL | `http://127.0.0.1:8000` (verified with `php artisan serve`) |
| Node.js / npm | Previously owner-verified as Node.js 26.13.0 and npm 11.20.0; these are historical local observations, not guaranteed current versions. |
| Git | Installed and verified: 2.52.0.windows.1 |

The XAMPP package version itself has not yet been recorded. The bundled database reports MariaDB 10.11.16; document this accurately as MariaDB rather than assuming it is Oracle MySQL.

## 1. Laravel

| Repository | Description | Classification |
|---|---|---|
| [laravel/laravel](https://github.com/laravel/laravel) | Laravel application starter project | Reference |
| [laravel/framework](https://github.com/laravel/framework) | Laravel framework source | Reference |
| [filamentphp/filament](https://github.com/filamentphp/filament) | Admin panels, forms, and tables | Optional candidate; evaluate against custom Bootstrap UI |
| [spatie/laravel-permission](https://github.com/spatie/laravel-permission) | Roles and permissions for Laravel | Optional candidate |
| [Maatwebsite/Laravel-Excel](https://github.com/SpartnerNL/Laravel-Excel) | Excel import and export | Optional candidate |

## 2. PHP

| Repository | Description | Classification |
|---|---|---|
| [php/php-src](https://github.com/php/php-src) | PHP language source code | Reference |
| [PHPMailer/PHPMailer](https://github.com/PHPMailer/PHPMailer) | Email sending library | Optional candidate |
| [CodeIgniter4/CodeIgniter4](https://github.com/CodeIgniter4/CodeIgniter4) | Alternative PHP framework | Alternative; not planned alongside Laravel |
| [ziadoz/awesome-php](https://github.com/ziadoz/awesome-php) | Curated PHP libraries and resources | Reference |
| [thedevdojo/wave](https://github.com/thedevdojo/wave) | Laravel-based SaaS starter | Reference/alternative starter |

## 3. JavaScript

| Repository | Description | Classification |
|---|---|---|
| [trekhleb/javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) | Algorithms and data structures learning reference | Reference |
| [chartjs/Chart.js](https://github.com/chartjs/Chart.js) | Charts and graphs | Optional candidate |
| [jquery/jquery](https://github.com/jquery/jquery) | DOM manipulation library | Optional; use only if needed |
| [axios/axios](https://github.com/axios/axios) | HTTP client for requests | Optional candidate |
| [SortableJS/Sortable](https://github.com/SortableJS/Sortable) | Drag-and-drop sorting | Optional candidate |

## 4. Bootstrap and admin UI references

| Repository | Description | Classification |
|---|---|---|
| [twbs/bootstrap](https://github.com/twbs/bootstrap) | Official Bootstrap framework | Core reference |
| [StartBootstrap/startbootstrap-sb-admin-2](https://github.com/StartBootstrap/startbootstrap-sb-admin-2) | Admin dashboard template | Reference |
| [ColorlibHQ/AdminLTE](https://github.com/ColorlibHQ/AdminLTE) | Bootstrap admin dashboard template | Reference |
| [coreui/coreui-free-bootstrap-admin-template](https://github.com/coreui/coreui-free-bootstrap-admin-template) | Bootstrap admin template | Reference |
| [StartBootstrap/startbootstrap-sb-admin](https://github.com/StartBootstrap/startbootstrap-sb-admin) | Admin dashboard UI | Reference |

Templates are references only. The project owner prefers a deliberate, custom-designed UI and has not approved adopting any template wholesale.

## 5. CSS

| Repository | Description | Classification |
|---|---|---|
| [animate-css/animate.css](https://github.com/animate-css/animate.css) | CSS animations | Optional |
| [necolas/normalize.css](https://github.com/necolas/normalize.css) | CSS normalization | Reference/optional |
| [tailwindlabs/tailwindcss](https://github.com/tailwindlabs/tailwindcss) | Utility-first CSS framework | Alternative; Bootstrap remains the chosen UI preference |
| [saadeghi/daisyui](https://github.com/saadeghi/daisyui) | Tailwind component library | Alternative; depends on Tailwind |
| [nostalgic-css/NES.css](https://github.com/nostalgic-css/NES.css) | Retro-style CSS library | Reference only |

## 6. HTML and learning resources

| Repository | Description | Classification |
|---|---|---|
| [whatwg/html](https://github.com/whatwg/html) | HTML standard | Reference |
| [mdn/learning-area](https://github.com/mdn/learning-area) | HTML, CSS, and JavaScript learning examples | Learning reference |
| [30-seconds/30-seconds-of-code](https://github.com/30-seconds/30-seconds-of-code) | Short code examples | Learning reference |
| [FrontendMentor](https://github.com/FrontendMentor) | Frontend practice resources | Learning reference; verify specific challenge repository |

## 7. Python

| Repository | Description | Classification |
|---|---|---|
| [python/cpython](https://github.com/python/cpython) | Python language source code | Reference |
| [pallets/flask](https://github.com/pallets/flask) | Lightweight Python web framework | Optional candidate |
| [fastapi/fastapi](https://github.com/fastapi/fastapi) | API framework | Optional candidate |
| [scikit-learn/scikit-learn](https://github.com/scikit-learn/scikit-learn) | Machine learning tools | Optional candidate for spoilage prediction |
| [Asabeneh/30-Days-Of-Python](https://github.com/Asabeneh/30-Days-Of-Python) | Python learning course | Learning reference |

## 8. MySQL and database references

| Repository | Description | Classification |
|---|---|---|
| [mysql/mysql-server](https://github.com/mysql/mysql-server) | MySQL server source | Reference |
| [datacharmer/test_db](https://github.com/datacharmer/test_db) | Sample employee database | Learning reference |
| [kanboard/kanboard](https://github.com/kanboard/kanboard) | PHP application with database examples | Reference |
| [phpmyadmin/phpmyadmin](https://github.com/phpmyadmin/phpmyadmin) | MySQL/MariaDB administration tool | Development tool/reference |
| [laravel/laravel](https://github.com/laravel/laravel) | Laravel application structure, including migrations | Reference |


## Current application implementation baseline

The stack above is no longer only a proposed direction. It was checked against the application repository `main` branch on 2026-12-12. The following versions are repository declarations or lockfile resolutions, not a claim about every developer's local machine:

| Component | Repository evidence | Current recorded version / constraint |
|---|---|---|
| PHP | `composer.json` | `^8.3` |
| Laravel framework | `composer.json` / `composer.lock` | `^13.17` / locked `v13.39.0` |
| Laravel Tinker | `composer.json` / `composer.lock` | `^3.0` / locked `v3.0.2` |
| Bootstrap | `package.json` / `package-lock.json` | `^5.3.8` / locked `5.3.8` |
| Bootstrap Icons | `package.json` / `package-lock.json` | `^1.13.2` / locked `1.13.2` |
| DataTables Bootstrap 5 integration | `package.json` / `package-lock.json` | `^3.1.5` / locked `3.1.5` |
| ExcelJS | `package.json` / `package-lock.json` | `^4.4.0` / locked `4.4.0` |
| jsPDF | `package.json` / `package-lock.json` | `^4.2.1` / locked `4.2.1` |
| jsPDF-AutoTable | `package.json` / `package-lock.json` | `^5.0.9` / locked `5.0.9` |
| Vite | `package.json` / `package-lock.json` | `^8.0.0` / locked `8.3.5` |
| Laravel Vite plugin | `package.json` / `package-lock.json` | `^3.1` / locked `3.2.0` |
| Python forecasting libraries | `requirements.txt` | Exact versions pinned in that file; includes NumPy, pandas, SciPy, statsmodels, and supporting packages |

### Implemented Python integration

Python is part of the implemented spoilage-prediction feature, not a separate Flask or FastAPI service. `SpoilagePythonService` launches the configured project virtual-environment executable and exchanges JSON with `scripts/spoilage/predict.py` and `scripts/spoilage/predict_many.py`. Laravel owns the application workflow, validation, persistence, and prediction records; Python performs the statistical forecasting/model work. The application also includes a model-training Artisan command and a Python prediction test script.

### Package and technology boundaries

- Bootstrap 5 and Bootstrap Icons are imported through the application CSS entry; DataTables uses its Bootstrap 5 integration.
- ExcelJS, jsPDF, and jsPDF-AutoTable are declared application dependencies for report exports.
- Vite and `laravel-vite-plugin` build the frontend assets.
- Filament, Spatie Laravel Permission, Laravel Excel, Chart.js, Axios, Tailwind, DaisyUI, Flask, and FastAPI remain reference/optional/alternative items in this document; do not describe them as installed or approved merely because they appear in the reference lists.
- The local environment table records owner-confirmed setup observations. Re-check versions on the actual machine before using them for troubleshooting or setup instructions.

## Usage rule

Before adding a package or template:
1. Identify the requirement it solves.
2. Check compatibility with the chosen Laravel/PHP versions.
3. Consider whether Bootstrap and native Laravel features already solve it.
4. Explain trade-offs to the project owner.
5. Add it to the approved stack only after a decision.
