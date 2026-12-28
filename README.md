# FlowerTrack IMS Documentation

This repository contains the project documentation for **FlowerTrack IMS**: requirements, architecture, database design, business rules, workflows, setup instructions, UI/UX standards, and development history.

The Laravel application source is maintained separately:

- **Application:** [wyntheprogrammer/flowertrack-ims](https://github.com/wyntheprogrammer/flowertrack-ims)
- **Documentation:** [wyntheprogrammer/flowertrack-ims-docs](https://github.com/wyntheprogrammer/flowertrack-ims-docs)

> This repository is documentation-only. Updating these files does not change the application source code or database.

**Source-code policy:** Complete PHP, JavaScript, Blade, migration, and executable test files belong only in the [FlowerTrack application repository](https://github.com/wyntheprogrammer/flowertrack-ims/tree/main). This repository intentionally keeps documentation, setup guidance, architecture, business rules, and concise test/verification summaries—not duplicate source-code snapshots.

## Start here

[Fresh installation](docs/SETUP_GUIDE.md#fresh-installation-with-test-data) · [Test accounts and proof checks](docs/SETUP_GUIDE.md#verify-the-presentation) · [PHP and Artisan commands](docs/PHP_COMMANDS.md)

**Already have an older copy?** Follow [Pull and reset the presentation database](docs/SETUP_GUIDE.md#pull-the-latest-version). Run Git commands inside the application folder.

For a new computer or a disposable demo, use the [Windows installation guide](docs/SETUP_GUIDE.md). New presentations need the default seed, separate stem photos, model training and forecast generation. The [daily observation guide](docs/DAILY_OBSERVATIONS.md) explains when changes enter the model.

## Current project baseline — 2026-12-28

The documentation has been reconciled against the current application repository's committed migrations, routes, services, and implementation. Use the current reference documents below rather than older dated status notes or prototype descriptions.

| Document | Purpose |
|---|---|
| [AI Context](docs/AI_CONTEXT.md) | Current project orientation, AI working rules, approved invariants, and known gaps |
| [Project Overview](docs/PROJECT_OVERVIEW.md) | Project purpose, users, and scope |
| [Requirements](docs/REQUIREMENTS.md) | Current implementation baseline, requirements, and retained decisions |
| [System Architecture](docs/SYSTEM_ARCHITECTURE.md) | Application structure, components, integrations, and deployment considerations |
| [Modules](docs/MODULES.md) | Module responsibilities, routes, and implementation map |
| [Database Schema](docs/DATABASE_SCHEMA.md) | Current schema reference derived from committed migrations |
| [Business Logic](docs/BUSINESS_LOGIC.md) | Approved inventory, order, payment, delivery, refund, and spoilage rules |
| [Workflows](docs/WORKFLOWS.md) | End-to-end operational workflows |
| [Development Plan](docs/DEVELOPMENT_PLAN.md) | Prioritized remaining work and deferred scope |
| [Development Progress](docs/DEVELOPMENT_PROGRESS.md) | Dated implementation checkpoints and verification history |
| [Changelog](docs/CHANGELOG.md) | Recorded project changes |

## Setup and development references

1. [Setup Guide](docs/SETUP_GUIDE.md) — Windows/XAMPP setup, dependencies, environment configuration, and verification.
2. [Technology Stack and References](docs/TECHNOLOGY_STACK_AND_REFERENCES.md) — frameworks, tools, and technical references.
3. [UI/UX Guidelines](docs/UI_UX_GUIDELINES.md) — shared interface and styling rules.
4. [Supplier UI Design Reference](docs/SUPPLIER_UI_DESIGN_REFERENCE.md) — approved Supplier dashboard and module-page visual reference.
5. [UI/UX Designer Subagent](docs/UI_UX_DESIGNER_SUBAGENT.md) — reusable design-review instructions.
6. [Database Engineer Subagent](docs/DATABASE_ENGINEER_SUBAGENT.md) — database design and integrity guidance.
7. [Backend Engineer Subagent](docs/BACKEND_ENGINEER_SUBAGENT.md) — Laravel backend implementation guidance.

## Important approved business rules

- Physical inventory is deducted only after actual customer pickup or successful delivery—not when an order is placed, paid, processed, or marked ready.
- A repeated fulfillment-completion request must not deduct stock twice.
- Each order requires one exact full payment; partial, split, installment, underpayment, and overpayment flows are outside the approved scope.
- Reservations are not physical stock-outs.
- Spoilage predictions are advisory; only recorded spoilage movements represent actual spoilage.
- Loose Stems and supplier-made finished Bouquets are supported. Bouquet component/BOM deduction is not approved.

See [Business Logic](docs/BUSINESS_LOGIC.md) for full rules and known implementation discrepancies.

## Development workflow

- Treat the application repository's current `main` branch, migrations, tests, and implementation as the source of truth for actual behavior.
- Review relevant documentation and repository-specific AI rules before changing application code.
- Work on one approved goal/module at a time.
- Update the relevant documentation after an approved implementation milestone and record commit/test evidence accurately.
- Keep application and documentation repository changes separate; a documentation commit does not imply an application change or release.
- Preserve useful dated history, but do not treat historical “next task” notes or prototype behavior as current instructions.

## Previously confirmed local development environment

The owner's previously reported Windows/XAMPP environment included:

- Project folder: `C:\xampp\htdocs\FlowerTrack`
- PHP: 8.3.36
- Composer: 2.11.1
- MariaDB: 10.11.16
- Node.js: 26.13.0
- npm: 11.20.0

These are historical local-environment details, not a guarantee of the current machine's installed versions. Check `composer.json`, `composer.lock`, `php -v`, `composer --version`, and the installed Node/npm versions before troubleshooting or changing dependencies. The application currently declares PHP `^8.3` and Laravel Framework `^13.17` in `composer.json`.

## Repository layout

```text
flowertrack-ims-docs/
├── README.md
├── docs/
│   ├── AI_CONTEXT.md
│   ├── BACKEND_ENGINEER_SUBAGENT.md
│   ├── BUSINESS_LOGIC.md
│   ├── CHANGELOG.md
│   ├── DATABASE_ENGINEER_SUBAGENT.md
│   ├── DATABASE_SCHEMA.md
│   ├── DEVELOPMENT_PLAN.md
│   ├── DEVELOPMENT_PROGRESS.md
│   ├── MODULES.md
│   ├── PROJECT_OVERVIEW.md
│   ├── REQUIREMENTS.md
│   ├── PHP_COMMANDS.md
│   ├── SETUP_GUIDE.md
│   ├── SUPPLIER_UI_DESIGN_REFERENCE.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── TECHNOLOGY_STACK_AND_REFERENCES.md
│   ├── UI_UX_DESIGNER_SUBAGENT.md
│   ├── UI_UX_GUIDELINES.md
│   └── WORKFLOWS.md
└── assets/
    └── ui-references/
```

For the latest task priorities, see [Development Plan](docs/DEVELOPMENT_PLAN.md). For the latest dated evidence, see [Development Progress](docs/DEVELOPMENT_PROGRESS.md).
