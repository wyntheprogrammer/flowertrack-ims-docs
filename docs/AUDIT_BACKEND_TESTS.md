# Audit Trail backend test coverage

> **Source-code policy:** This document records test scope and historical verification only. The executable test source belongs in the FlowerTrack application repository, not in this documentation repository.

Current test file: [tests/Feature/AuditBackendTest.php](https://github.com/wyntheprogrammer/flowertrack-ims/blob/main/tests/Feature/AuditBackendTest.php)

## Coverage

The Audit backend feature tests cover:

1. Creation and successive changes preserving previous/new values and actor identity.
2. Exclusion of credentials, tokens, private paths, and nested payloads.
3. Audit writes rolling back with the surrounding business transaction.
4. Rejection of Audit model updates and deletes.
5. Login, logout, and failed-password HTTP events.
6. Supplier denial of Admin-only Audit data access.
7. Invalid requests recorded without retaining raw input.
8. Manila date boundaries, search, filters, and read-only data access.
9. Cancellation history and released reservations without stock deduction.
10. Order edits recording deleted/replacement item snapshots.
11. Export datasets including all matching rows, not only the visible page.

## Historical verification record

The owner reported on **2026-11-10** that all 11 dedicated Audit tests passed and the full application suite passed **89 tests / 1,247 assertions**. The production build was also reported successful.

These are historical owner-reported results, not a claim that the current application branch was tested during this documentation cleanup. Re-run the tests against the current application branch when validating a new change.

```powershell
php -l tests/Feature/AuditBackendTest.php
php artisan test --filter=AuditBackendTest
```

## Verification limits

- Backend export-selection tests do not prove that browser-generated PDF, Excel, or Print output renders correctly.
- Model-level protections do not make the database tamper-proof against privileged direct SQL.
- Do not use migrate:fresh, RefreshDatabase, or destructive database resets against the owner's application data.
