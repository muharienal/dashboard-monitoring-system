<div align="center">

<img src="public/assets/img/logo-dms.svg" alt="DMS" width="90">

# DMS v2: Dashboard Management System

Daily availability and utilization monitoring for the vehicle and heavy equipment fleet of **PT Petrokopindo Cipta Selaras**, rebuilt from PHP native + Tableau Public into a single Laravel app with real-time dashboards.

![Laravel](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4?logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB%20%2F%20MySQL-003545?logo=mariadb&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)
![Tests](https://img.shields.io/badge/tests-112%20passing-6C9A3B?logo=php&logoColor=white)
![Status](https://img.shields.io/badge/status-deployed-success)

</div>

---

## Overview

Five fleet units (external transport, internal transport, and heavy equipment in three regions) record how many hours each vehicle spent **running, standby, broken, under repair, or in preventive maintenance** every day. The old system stored this in PHP pages and pushed it to Tableau Public, which meant manual extracts, stale numbers, and duplicated logic.

DMS v2 replaces both with one Laravel app:

- Dashboards are calculated **directly from the input table** and refresh about 15 seconds after new data is saved. No Tableau, extracts, or republishing.
- The Tableau formulas were re-implemented in one place and checked against the old numbers.
- All front-end libraries are bundled, so the app runs on a server **without internet access**.

## Screenshots

| Home | Fleet unit dashboard |
| :---: | :---: |
| ![Home](docs/screenshots/home.jpg) | ![Fleet unit dashboard](docs/screenshots/dashboard-bidang.jpg) |

<sub>All data in the screenshots is fictitious.</sub>

## Features

**Daily input**
- Spreadsheet-style grid per fleet unit: enter running, broken, repair, and PM hours; standby is filled in automatically so each day adds up to 24 hours.
- Keyboard-friendly (Enter, arrow keys, `Ctrl` + `S`), unsaved rows highlighted, daily totals and availability under the grid.
- Import from and export to Excel.
- Column permissions per role, enforced on the server, with conflict detection when two people edit the same cell.

**Dashboards**
- **Home**: fleet-wide availability, utilization, active units, repair hours, a written summary compared with the previous period, and progress per fleet unit.
- **Fleet unit dashboard**: units per month and per day, hour composition, and the vehicles with the most repair hours.
- **Availability, Utilization, Repairs, Reports**: cross-unit views with filters by year, month, date, fleet unit, and vehicle type, each exportable to Excel.
- **Comparison**: ranks the five fleet units by availability and utilization, with change from the previous period.
- **Monthly report** ready to print or save as PDF.
- **TV mode**: a dark, auto-rotating full-screen dashboard for monitors.

**Fleet and accounts**
- Vehicle lifecycle: start date, deactivation with a reason, reactivation, transfer between types or units, and number changes, all without losing history.
- Vehicle profile and quick search by number.
- Change history (who changed what, and when).
- Account management with online status, forced logout, and password reset requests.
- Installable as a web app (PWA) with an offline page.

## Under the Hood

**Formulas.** Per-row calculations live in [`app/Support/JamKerja.php`](app/Support/JamKerja.php) and aggregates in [`app/Services/DashboardService.php`](app/Services/DashboardService.php):

```text
standby           = 24 − (running + broken + repair + PM)
availability_rate = (running + standby) / 24 × 100
utilization       = RUNNING if running > 4 with no broken/repair/PM hours, or running is the largest value
                    STANDBY if not RUNNING and standby is the largest value
                    BROKEN  otherwise
```

**Legacy issues fixed during the migration**, among others:
- Several endpoints of the old app could read, write, and delete data **without logging in**, and one was open to SQL injection.
- Orphaned rows in a trigger-maintained pivot table inflated Tableau totals; dashboards now read the source table directly.
- Saving sent whole rows, so maintenance staff could overwrite running hours entered by another team; saves now merge only the columns each role may edit.
- Validation existed only in the browser, which let negative hours into the data; values are now validated on the server and by a database `CHECK` constraint.

The full list, the Tableau-to-Laravel formula mapping, the old-to-new page map, and verification results are in [docs/TECHNICAL-NOTES.id.md](docs/TECHNICAL-NOTES.id.md) (Indonesian).

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend | PHP 8.2, Laravel 11 |
| Database | MariaDB 10.4+ / MySQL 8.0.16+ |
| Frontend | Blade, Bootstrap 5, Font Awesome, Chart.js, SheetJS (all bundled in `public/assets/vendor`) |
| Hosting | IIS (`public/web.config`) or Apache (`public/.htaccess`) |
| Testing | PHPUnit feature tests for formulas, permissions, save conflicts, and dashboard figures |

## Getting Started

### Prerequisites

- PHP 8.2+ with `pdo_mysql`, `mbstring`, `openssl`, `xml`, `ctype`, `fileinfo` (and `intl`, recommended)
- Composer
- MariaDB 10.4+ or MySQL 8.0.16+

No Node.js or npm is needed.

### Installation

```bash
git clone https://github.com/muharienal/Dashboard-Monitoring-System.git
cd Dashboard-Monitoring-System

composer install
cp .env.example .env
php artisan key:generate
```

Create an empty database, set its name and credentials in `.env`, then:

```bash
php artisan migrate
php artisan db:seed      # master data and the first admin account
php artisan serve
```

Sign in with the admin account defined by `DMS_ADMIN_USERNAME` and `DMS_ADMIN_PASSWORD` in `.env` (default `admin` / `Admin#12345`), and **change the password right away**.

For IIS or Apache, point the site to the `public/` folder and give the web server write access to `storage/` and `bootstrap/cache/`.

### Migrating from the Old System

The old `db_dashboard` database is only read, never changed:

```bash
# set LEGACY_DB_* in .env first
php artisan dms:import-legacy --with-master-data
```

The command can safely be run more than once. See [docs/TECHNICAL-NOTES.id.md](docs/TECHNICAL-NOTES.id.md) for options and results.

### Running Tests

```bash
php vendor/bin/phpunit
```

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `DMS_REFRESH_DETIK` | `15` | Seconds between checks for new data |
| `DMS_TOP_N_MAINTENANCE` | `30` | Number of vehicles in the "most repairs" chart |
| `DMS_IDLE_MENIT` | `120` | Minutes without activity before automatic logout (`0` = off) |
| `SESSION_LIFETIME` | `480` | Minutes until an idle session expires |
| `LEGACY_DB_*` | | Old database, used only by `dms:import-legacy` |

## Roles

| Role | Dashboards | Input | Editable columns | Vehicles and accounts |
| --- | --- | --- | --- | --- |
| Admin | ✔ | All units | All | ✔ |
| Fleet unit (*Bidang*) | ✔ | All units, or one assigned unit | Running, broken | ✘ |
| Maintenance (*Pemeliharaan*) | ✔ | All units | Repair, PM | ✘ |
| Management (*Manajemen*) | ✔ | ✘ | | ✘ |

A unit can be set to "all columns open", which lets both input roles edit every column.

## Project Structure

```text
app/
├── Console/Commands/ImportLegacy.php   # migration from the old database
├── Services/DashboardService.php       # all dashboard queries (Tableau replacement)
├── Services/InputService.php           # validation, column permissions, merge, conflicts
└── Support/JamKerja.php                # per-row formulas
resources/views/                        # Blade: layout, input, dashboards, reports, TV mode
public/assets/                          # CSS, JS, fonts, and bundled vendor libraries
docs/
├── TECHNICAL-NOTES.id.md               # detailed technical notes (Indonesian)
└── CHANGELOG.id.txt                    # release notes for each update package (Indonesian)
tests/Feature/
```

## Author

**Muhammad Arienal Haq** ([@muharienal](https://github.com/muharienal)), IT, PT Petrokopindo Cipta Selaras
