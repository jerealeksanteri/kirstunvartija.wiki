# Download gate

## The promise

> **The sum of the MobilePay rows removed from the statement equals the sum of the vouchers' bank lines.**
>
> Σ removed statement rows = Σ over all sales points of (debit − credit) on the lines `Pankki` and `Netto (siirtosaamisia vastaan)`.
>
> Until that holds, and every payout on the statement is reconciled, the app produces nothing to download.

This is the most important property of the app. The user imports the cleaned statement ([tiliote](Glossary#tiliote)) into [Kitsas](Glossary#kitsas) and enters the voucher lines by hand. A MobilePay row removed from the statement without a matching bank line on a voucher ([tosite](Glossary#tosite)) would make that money disappear from the books without any error anywhere: the statement would import fine, the vouchers would balance, and only the bank balance at the year end would disagree, months later. The gate makes this impossible by construction.

The gate is computed in `bookkeep()` in [`index.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/index.ts):

```ts
const removed = statement.rows.filter((r) => r.kind === 'mobilepay');
const removedCents = removed.reduce((sum, r) => sum + r.amountCents, 0);
const voucherNetCents = [...reconciliation.current, ...reconciliation.previousYear]
  .flatMap((t) => t.voucher)
  .filter((l) => l.bank)                               // 'Pankki', 'Netto (siirtosaamisia vastaan)'
  .reduce((sum, l) => sum + l.debit - l.credit, 0);

const reasons = [...new Set(reconciliation.matches.flatMap((m) => (m.reason === null ? [] : [m.reason])))];
if (reasons.length === 0 && removedCents !== voucherNetCents) reasons.push(/* the general message */);
const gate = reasons.length === 0 ? { open: true } : { open: false, reasons };
```

## What a closed gate blocks

| Output | Gate open | Gate closed |
|---|---|---|
| Cleaned statement | `cleaned` holds the bytes; "Lataa puhdistettu tiliote" is enabled, with "Poistettu N MobilePay-riviä, jäljellä M." | `cleaned` is `null` (the bytes are never built); the button is disabled |
| Voucher lines | Tables with copy buttons | Each table is replaced by "Tositerivejä ei voi ladata – katso syy yhteenvedosta."; amounts have no copy buttons |
| Voucher attachments | `attachments` holds one per sales point | `attachments` is `null` (never built); the buttons are disabled with the tooltip "Ei voi ladata – katso syy yhteenvedosta." |

The reconciliation table, the totals, the reference split, the refunds and the summary stay visible, so the user can find the cause. Above the disabled button the summary shows a callout titled `Puhdistettua tiliotetta ja tositerivejä ei voi ladata:` that lists every reason, followed by any saldo chain errors (which usually explain a "missing" settlement).

## Blocking conditions

Each MobilePay row on the statement is matched to a settlement (see [Settlements and reconciliation](Settlements-and-Reconciliation#matching-to-the-statement)). A match whose status is not `ok` carries a reason, and every such reason closes the gate. In the messages:

- `<sp>` is the sales point ([myyntipaikka](Glossary#myyntipaikka)) read from the statement row's reference, written `Name (12345)` when a name is known and `12345` otherwise ([Recognition rules](Recognition-Rules#sales-point-names));
- `<date>` is the settlement date read from the reference's `paiva` group as `d.m.yyyy`, or the [OP](Glossary#op) booking date if the pattern has no such group;
- amounts are written like `1 234,50 €` (no-break space grouping, decimal comma, a real minus sign).

| # | Condition | Status | Exact message |
|---|---|---|---|
| 1 | The report starts in the middle of this settlement's period (its opening balance is not zero) | `incomplete` | `Myyntipaikan <sp> raportti alkaa kesken tilitysjakson, joten tilitykseltä <date> puuttuu rivejä. Puhdistettua tiliotetta ja tositerivejä ei voi ladata, ennen kuin lataat raportin, joka alkaa aikaisemmasta päivästä.` |
| 2 | No report has a settlement with this reference (no report for the sales point, a report that ends too early or starts too late, or a ledger that failed on the saldo chain) | `missing` | `Tiliotteella on myyntipaikan <sp> tilitys <date>, jota ei löydy raporteista. Lataa myyntipaikan <sp> raportti, joka kattaa tämän päivän.` |
| 3 | The statement amount differs from the payout in the report | `difference` | `Myyntipaikan <sp> tilityksen <date> summa raportissa (<payout> €) ei vastaa tiliotetta (<statement amount> €). Selvitä ero ennen latausta.` |
| 4 | The amounts agree, but the settlement's own rows do not add up to its payout | `check` | The same text as 3, with the rows' sum as the report figure |
| 5 | None of the above, yet Σ removed rows ≠ Σ bank lines | — | `Tiliotteelta poistettavien MobilePay-rivien summa (<removed> €) ei vastaa tositerivien nettosummaa (<voucher net> €). Puhdistettua tiliotetta ja tositerivejä ei voi ladata.` |

Rules for combining them:

- The reasons are collected in the order of the matches (OP booking date, then sales point). Identical texts appear once.
- Condition 5 is evaluated **only when 1–4 found nothing**. When a settlement is missing or differs, the sums disagree as well, and the specific message is the one that says what to do.
- A statement without any MobilePay rows has an open gate: zero removed, zero on vouchers.

Without a usable statement there is no result at all (the notice `Lisää OP:n tiliote.`). Without any report every MobilePay row is condition 2, plus the notice `Lisää MobilePayn raportit.`

## What does not block

These are shown as warnings or information, and downloads stay available:

- **Rows that only look like payouts** (`suspect`): they are not removed, so they need no voucher line.
- **Files that could not be used** (unknown, unreadable, a second statement, a report without `Viesti`): they simply contribute nothing. If a settlement on the statement needed them, condition 2 blocks.
- **A failed saldo chain** for a sales point with nothing on this statement.
- **Unknown row types:** they are part of the settlement's sums, so the money still reconciles. They get a voucher line marked as needing action, and the summary lists them under "Vaatii toimenpiteen:". If the payout row's own type is unknown, no settlement is found and condition 2 blocks; the file list then [names the types](Recognition-Rules#a-report-without-a-known-settlement).
- **Top-ups** ([saldon korotus](Glossary#saldon-korotus)), refunds, duplicates between overlapping reports, settlements of other months, rows not yet paid out, an incomplete period that is not on this statement, and a statement that spans several months.
- **A voucher attachment that cannot be built** because the sales point's reports have different headers: only that attachment shows `Raportit ovat eri muodossa. Lataa myyntipaikan raportti yhtenä tiedostona, niin liite voidaan muodostaa.` instead of its button (see [Byte-exact outputs](Byte-Exact-Outputs#different-headers)).

## Why the sum check is the last line of defence

Conditions 1–4 look at one settlement at a time. Each of them is a known way for a row to lack its voucher line. Condition 5 does not care why: it compares the two numbers the promise is about, after everything else has run. That makes it the safety net for:

- **Mistakes nobody listed.** Example (tested): the same payout appears twice on the statement. Both rows match the one settlement and both are `ok`, but the settlement is counted once in the totals. Removed = twice the payout, vouchers = once. No per-row status sees anything wrong; condition 5 does.
- **Future code changes.** A refactor that drops a row type from the totals, puts a row in neither year bucket, or stops marking a bank line would make the vouchers disagree with the statement. The gate would close with the general message instead of letting a wrong file out. The gate recognises the bank lines by the `bank` mark that `buildVoucher` sets, not by their labels, so renaming a label does not affect it.
- **Settings that change what is recognised.** Whatever the payer names, pattern or column names, the removed set and the voucher set are compared as money.

Because the two sides are computed independently (removed rows straight from the statement, bank lines from the report rows via the totals), agreement to the cent is strong evidence that every removed row is booked exactly once.

## The attachment follows the same rule

A voucher attachment exists only when the gate is open, and it contains the original rows of exactly the counted settlements. For each sales point, the sum of `Summa` over its non-payout rows equals that sales point's bank lines (current plus previous year), and the sum of its payout rows equals minus the statement rows removed for it. The test `builds one attachment per sales point whose sums match the voucher` checks both.

## Tests

In [`index.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/index.test.ts):

- `opens the gate only when removed rows equal the voucher net` (a normal month and a January with a cross-year weekly settlement)
- `closes the gate for a mid-period report start`, `… for a missing report`, `… for a difference`
- `closes the gate with the general message when the sums differ for another reason` (the duplicated payout)
- `falls back to the OP booking date when the pattern has no paiva group`
- `keeps the gate open when the incomplete period is not on the statement`
- `has no attachments while the gate is closed`

A new blocking condition needs: its reason on the match (or in `bookkeep()`), a test here, the message in both user guides and its pair of fragments in `MESSAGES` ([Development](Development#user-facing-messages)).
