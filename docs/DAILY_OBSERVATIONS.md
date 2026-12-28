# Live Daily Batch Observations

**Last reconciled:** 2026-12-28

Inventory movements update daily observations. The next ordinary movement can fill earlier gaps for that batch. Opening Spoilage Prediction or running `php artisan spoilage:train` also checks completed days. Login and logout only record authentication activity in this context. Eligible live drafts can affect forecasts today.

## Live observations

**Current schema note:** inventory batches and daily observations do not contain harvest-date or expiry-date columns. The received date is the receipt/FIFO date; do not reintroduce harvest/expiry fields or infer missing history from them.

1. Stock-In creates the batch and signed receipt movement, then creates its observation for the movement's **Asia/Manila calendar date**, all in the inventory transaction.
2. Every new spoilage Stock-Out, other-use Stock-Out, completed pickup/delivery issue, receipt correction or batch-metadata movement invokes the same synchronous observer.
3. The observer replays that batch's signed movement history and rebuilds the affected day's draft. It never adds a movement quantity to an existing observation counter.
4. The existing unique batch/date constraint and parent Flower/batch locks protect one observation per day. A matching request-key retry returns the existing inventory operation and creates neither another movement nor another observation.
5. Drafts have is_complete=false and verified_at=null. No scheduled command or page refresh is required for Stock-In or subsequent movements to populate them.
6. On a new day, the first movement creates that day's draft when enough ledger information is available. A day with no movements is created by closing.

Quantities are always in the item's own base unit: loose Stem or supplier-made finished Bouquet. Receiving conversions are snapshotted; there is no bouquet assembly/BOM deduction.

Receipt-day opening includes the initial receipt. On other ordinary days, opening is the preceding closing balance. For eligible rows:

    opening_quantity - spoiled_quantity - released_quantity = closing_quantity

Example: receive 100 stems, record 5 spoiled, and fulfill 20 stems: the same draft becomes opening 100, spoiled 5, released 20, closing 75. It remains incomplete until closing. Replaying any request does not change those totals again.

## Past days and gaps

If a batch has stock on December 10 and the next ordinary movement is on December 12, the observer reconciles the ledger through December 11. When the batch carried 30 units and had no movements on December 11, the row has 30 opening, zero spoiled, zero released and 30 closing. December 12 remains a live draft. A depleted batch does not keep accumulating zero-opening days. Unverifiable gaps stay excluded.

The general closing service uses a checkpoint and processes up to seven dates per pass by default. Manual training repeats passes before model selection. The browser coordinates multiple requests, so leave the page open until the check finishes. There is no scheduled midnight job. A new calendar date alone does not run code.

## Corrections, invalidation and concurrency

The observer runs before the inventory transaction commits. A failure later in Stock-In, pickup/delivery completion or draft recording rolls back the operation, movements, stock and observations together.

Late movements invalidate affected collector-owned history. The changed day's row is rebuilt as a draft, and an existing current-day draft is refreshed when affected. Past dependent rows are reverified by catch-up. The closing checkpoint is rewound to the earliest affected eligible date, bounded by activation.

The checkpoint has a revision counter. Closing advances only if both its pending date and revision are unchanged. A movement arriving during closing therefore leaves the date pending for retry, rather than silently advancing over invalidated history.

Receipt/date corrections remain conservative: affected historical days and the correction day are excluded from forecasting when their history cannot be verified. Correction deltas are never labeled spoilage or sales. Diagnostic quantities may be present on an excluded draft, but that is not eligible model history. Storage changes within a day also exclude that day; later stable days can become eligible.

Backdated received dates do not fabricate outcomes before the first recorded receipt movement. Unknown storage is not inferred. Incomplete, unsupported or inconsistent ledgers remain excluded. Existing imported observations with another/null source are preserved rather than overwritten by this collector.

## Prediction eligibility

Python does not connect to the database directly. Laravel supplies eligible history from batch_daily_observations to Python.

Earlier dates require completed observations. Today’s eligible `inventory-ledger-v1` draft can participate before closing. Rows with an exclusion reason, invalid quantities or a nonpositive opening are skipped. If one batch has live activity, eligible untouched batches for the same stem contribute yesterday’s positive closing stock to today’s denominator without creating duplicate physical movement.

Each bouquet has a primary stem for forecasting. Multiple bouquets can share that stem. Each batch captures its stems-per-bouquet count. The system converts opening and spoiled quantities to stem equivalents for modeling only. It deducts physical stock in the product’s own unit.

For example, two spoiled bouquets with six stems each contribute 12 spoiled stem equivalents. The inventory loses two bouquets. The stem’s rate uses all eligible opening exposure for that date. A changed rate can still round to the same visible estimate. See [training and risk](BUSINESS_LOGIC.md#flower-level-arima-forecasting).

## Receipt age and current stock

A receipt on December 25 has age zero that day. Its seven-day forecast starts December 26 and uses ages 1–7. A December 1 receipt uses ages 25–31 for the same dates. If factors exist only through age 29, the old batch uses the original ARIMA rates for ages 30 and 31. Only completed prior days supply age evidence. See [batch age and risk](BUSINESS_LOGIC.md#batch-age).

## Preserved business rules

- Pending orders reserve stock. See the [pickup timing caveat](BUSINESS_LOGIC.md) before demonstrating early pickup payments. The current implementation can issue stock when payment is confirmed before collection.
- Actual collected pickup and successful delivered completion consume the active reservation and issue stock once, using the existing inventory flow and FIFO rules.
- Manual spoilage is recorded through Inventory Stock-Out, with the existing remarks and partial/full depletion behavior.
- Sales, payments/refunds, reservations, proof requirements, authorization and physical stock accounting are unchanged.
- Observations are derived records. They do not make additional stock deductions.

## Check and recover

Follow the [setup guide](SETUP_GUIDE.md) for the first run. To inspect pending dates without saving, run `php artisan spoilage:close-days --preview`. Running the same command without `--preview` performs a closing pass. Inspect a completed date with `php artisan spoilage:collect-observations 2026-12-11`. Use `php artisan help spoilage:collect-observations` before manual confirmation. Saving requires an eligible actor and verified movement history.

For a non-destructive check, query existing records for a batch ID from your installation.

```sql
SELECT batch_id, observation_date, opening_quantity, spoiled_quantity,
       released_quantity, closing_quantity, is_complete, exclusion_reason
FROM batch_daily_observations
WHERE batch_id = 1
ORDER BY observation_date DESC
LIMIT 14;
```

Check the date sequence, balance equation and exclusion reasons. In a disposable test database, record a movement twice on the same date with distinct transactions and verify that one batch/date row reflects both. Open Spoilage Prediction and confirm the training check runs. An unchanged second check can reuse saved results.
