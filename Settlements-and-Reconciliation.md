# Settlements and reconciliation

This page follows the MobilePay report rows from parsing to voucher lines. The code is in [`settlements.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/settlements.ts) (ledgers and periods) and [`reconcile.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/reconcile.ts) (matching, totals, voucher lines, the year boundary). All amounts are integer cents.

In short: the rows of each sales point ([myyntipaikka](Glossary#myyntipaikka)) are put in order by the saldo chain, joined across files, and cut into settlement periods at every payout row. Each payout ([tilitys](Glossary#tilitys)) on the [OP](Glossary#op) statement ([tiliote](Glossary#tiliote)) is matched to its period by reference. The matched periods are summed per sales point into balanced voucher lines, and rows from an earlier year go to their own section.

## The saldo chain

The report is the sales point's ledger. For two consecutive rows of the same sales point:

```
row.Saldo = previous.Saldo + row.Summa
```

The code uses this as the definition of order. It never sorts rows by time or booking date, because MobilePay's own order is what defines a settlement, and booking dates can tie or straddle a payout.

## Orientation of one file

`buildLedgers` first splits every report file into slices: one slice per sales point per file, in the file's own order. Each slice is oriented on its own (`orient`):

| Chain holds … | Result |
|---|---|
| forwards only | the slice as it is (oldest first) |
| backwards only | the slice reversed (the file was newest first) |
| both ways, more than one row | the [kirjauspäivä](Glossary#kirjauspäivä) of the first and the last row decide: earlier first → as is; later first → reversed; **equal → error** |
| neither way | error naming the first row where the order that holds longer breaks |

The chain holds both ways only when every row's amount is minus the previous one's (for example a single sale followed by its payout with no fee row). With equal first and last dates, nothing can tell the order, so the app refuses instead of guessing:

- `Rivien järjestystä ei voi päätellä (tiedosto <file>) – lataa raportti uudelleen.`
- `Saldo ei täsmää rivillä <n> (tiedosto <file>) – tiedosto on muokattu tai rivejä puuttuu.` (a broken chain inside a file: a row was edited or deleted, or the file was sorted)

## Joining files

Then, per sales point, the oriented slices are joined:

1. **Sort** the slices by the booking date of their first row. The sort is stable, so slices starting on the same date keep the order in which their files were dropped.
2. **Walk** the rows of all slices in that order. A row whose de-duplication key (all raw fields except the customer's name and phone and the payment solution, see [Recognition rules](Recognition-Rules#report-rows)) was already seen is skipped and counted as a duplicate. The set of seen keys is shared by all sales points, but each key contains the short number, so rows of different sales points never collide.
3. **Check the chain** between every kept row and the previous kept row. When the break is at a file boundary the message is `Saldo ei täsmää tiedostojen <a> ja <b> välillä – raporttien väliin jää aukko.` (the reports leave a gap); otherwise it is the in-file message above.

So overlapping reports are fine: identical rows count once, and the summary says `N päällekkäistä riviä ohitettu.` A combined file and per-sales-point files can be mixed. A gap is an error, because rows in the gap would be missing from a settlement.

An error makes that sales point's ledger fail as a whole. Its settlements are then not found, so the statement rows that belong to them become "missing" and close the [download gate](Download-Gate); the ledger error is listed next to the gate's reasons ("Raportin rivejä ei voitu lukea:" when the gate is open, because the sales point has nothing on this statement). Other sales points are unaffected.

## Settlement periods

A settlement period is every row after the previous payout row (type [Maksu suunniteltu](Glossary#maksu-suunniteltu)), **that payout row included**. That is the only thing that closes a period:

- Booking dates do not matter, so daily, weekly and monthly payouts work the same way, and so does a daily payout that covers several days because the balance was negative.
- Top-ups (`Laskutettu saldon korotus`), credit notes, corrections and unknown row types are ordinary rows of the period they fall in.
- Rows after the last payout form an **open** period (`end: 'open'`): not yet paid out.

Per period the code keeps the rows, the payout's reference and amount (`payoutCents` = −`Summa` of the payout row, a positive number), the opening balance, the first and last booking date over all rows, the sum per row type (payout excluded) and the unknown types with count and sum.

### Incomplete first period

A period always starts from a zero balance. The opening balance of a ledger is `Saldo − Summa` of its first row. If it is not zero, the report starts in the middle of a period and the first period lacks rows. Only the **first** period of a sales point can be incomplete; a missing piece later on is a chain error.

An incomplete period (`incomplete-start`):

- is not checked for its internal sum (it would always disagree) and is **not** a reconciliation error: its status is "Raportti alkaa kesken", shown in neutral colours;
- is not counted in any total, and if it is on the statement it closes the download gate with `Myyntipaikan <sp> raportti alkaa kesken tilitysjakson, joten tilitykseltä <date> puuttuu rivejä. Puhdistettua tiliotetta ja tositerivejä ei voi ladata, ennen kuin lataat raportin, joka alkaa aikaisemmasta päivästä.`;
- is ignored completely when it is not on the statement (the user downloaded a wide report that starts mid-period long before this month). It is not listed under "other months" either.

The cure is always a report that starts earlier.

### Internal check

For a complete period, the sum of `Summa` over all rows except the payout must equal the payout (`payoutCents`). Otherwise the period gets `sum-mismatch`. Given an unbroken saldo chain, this happens exactly when the payout does not bring the balance back to where the period started (zero), for example a partial payout.

## Matching to the statement

Every statement row of kind `mobilepay` is matched by its comparison key to the period whose payout reference has the same key ([Recognition rules](Recognition-Rules#settlement-reference)). If two periods had the same key, the first one wins. The matches are listed by OP booking date, then sales point.

| Status | When | Shown as |
|---|---|---|
| `missing` | No period has this reference | "Ei raportissa" (error) |
| `incomplete` | The period is an incomplete first period | "Raportti alkaa kesken" (neutral) |
| `difference` | Statement amount ≠ `payoutCents` | "Ero" (error), with both amounts and the difference |
| `check` | Amounts agree, but the period's internal check failed | "Tarkistettava" (warning) |
| `ok` | Everything agrees to the cent | "Täsmää" |

Each status except `ok` carries the message that blocks downloads; the exact texts are on [Download gate](Download-Gate#blocking-conditions). For `check`, the message's "report" figure is the rows' own sum, because that is the figure that disagrees.

Notes that do not change the status are attached to the match:

- a top-up in the period: `Saldo oli negatiivinen, ja MobilePay laskuttaa <amount> € erikseen. Kirjaa lasku sen maksun yhteydessä.`;
- an unknown row type: `Tilityksessä on tuntematon rivityyppi <type> (<n> kpl, <amount> €).` The summary also lists it under "Vaatii toimenpiteen:".

Reconciliation is done with the `Summa` column only. `Palkkio` and `Nettosumma` are never read, so they cannot disagree with anything.

Besides the matches, the result lists:

- **`notOnStatement`:** complete periods that end in a payout but match no statement row: "Tilitykset muilta kuukausilta, ei vaikutusta" (settlements of other months, no effect). Expected when the report range is wider than the statement.
- **`unpaid`:** open periods with at least one row dated within the statement's range: `Myyntipaikan <sp> rivejä <range> ei ole vielä tilitetty.` These are sales the bank has not received yet.
- **`suspects`:** rows that only look like payouts ([Recognition rules](Recognition-Rules#mobilepay-rows-on-the-statement)).

## Totals per sales point

Only matched periods with a status other than `incomplete` (and `missing`, which has none) are summed, each period once even if two statement rows point to it. Every non-payout row of such a period is added to its sales point's totals in one of two buckets: the current year or the previous year (see [The year boundary](#the-year-boundary)).

Per sales point and bucket:

| Figure | From |
|---|---|
| Myynti brutto (gross sales) | sum of `sale` rows ([Toteutunut](Glossary#toteutunut)) |
| Hyvitykset (refunds) | sum of `refund` rows, and each refund separately |
| Palkkiot (fees) | sum of `fees` rows, that is [Palkkiot vähennetty](Glossary#palkkiot-vähennetty) only |
| Muu rivi (other) | sum per raw type name of top-ups, credit notes, corrections and unknown types; non-zero ones only |
| Netto | sum of all of the above = the sales point's share of the removed statement rows |
| Tilityksiä | the number of settlements counted |

**Fees come only from `Palkkiot vähennetty` rows.** A fee also appears per payment in the `Palkkio` column, but only the daily row moves the balance, and reading both would count the [palkkio](Glossary#palkkio) twice. Fees are not split by reference.

The sales points are sorted by display name (Finnish collation), then by number. The name comes from Maksulinkit's settings when the number matches, otherwise from the report.

### Reference split

If at least one sale of a sales point (in that bucket) has a valid [vakioviite](Glossary#vakioviite) as its message ([rule](Recognition-Rules#vakioviite-in-a-payments-message)), gross sales are split:

- one entry per reference (whitespace removed), with gross sales and the number of payments, sorted numerically;
- one entry "Ilman viitettä" for all other sales, with a list of those payments (date, amount, message) for investigation. The list is hidden from print, because messages are free text.

If no sale has a reference, there is no split, and the voucher has a single "Myynti" line.

### Refunds

Every [hyvitys](Glossary#hyvitys) row is kept separately with its booking date, amount and message. A refund usually returns one event's ticket, but its message is free text, so the app does not try to assign it to a reference. It gets its own voucher line, so the user can book it to the same account and project as the original sale. The summary counts them: `N hyvitystä raporteissa. Tarkista, että ne on kirjattu oikein.`

## Voucher lines

`buildVoucher` produces the lines of one [tosite](Glossary#tosite) per sales point and bucket, in this order. Amounts are positive cents in either the debit or the credit column. Internally each line is a signed value, debit − credit; a positive value goes to debit and a negative one to credit. Lines whose value is zero are left out.

| Line (`label`) | Signed value | Notes |
|---|---|---|
| `Pankki` (current year) or `Netto (siirtosaamisia vastaan)` (previous year) | + net | The bank line |
| `MobilePay-palkkiot` | − fees (fees are negative, so this is a debit) | |
| `Myynti, viite <ref>` per reference, then `Myynti ilman viitettä` | − gross per reference | Only with a reference split |
| `Myynti` | − gross | Without a reference split |
| `<type> <d.m.yyyy>` per refund (e.g. `Hyvitys 3.12.2026`) | − refund (a debit) | The message as `detail` (hidden from print); "valitse tili Kitsaassa" |
| `<raw type name>` per other type | − sum | "valitse tili Kitsaassa"; an unknown type also gets `Tuntematon rivityyppi – selvitä, mitä se on, ennen kuin kirjaat.` |

**The voucher always balances.** Net is by definition the sum of the sales, refunds, fees and other rows, so

```
net − fees − sales − refunds − others = 0   →   Σ debit = Σ credit
```

for every sales point and bucket, whatever row types occur. The UI shows the totals row as "Yhteensä (debet = kredit)". No accounts are named: the chart of accounts is in [Kitsas](Glossary#kitsas), and the user picks accounts and projects there.

Each figure has a copy button that copies `1234,50` (no grouping, decimal comma, `-` for negatives) for pasting into Kitsas, while the screen shows `1 234,50` with a no-break space and a real minus sign. While the gate is closed, each voucher table is replaced by "Tositerivejä ei voi ladata – katso syy yhteenvedosta." and the copy buttons are left out.

## The year boundary

The year is decided **per row**. A non-payout row of a counted settlement goes to the previous-year bucket when

```
year(row's Kirjauspäivä in the report)  <  year(OP Kirjauspäivä of the statement row it was matched to)
```

and to the current bucket otherwise. Consequences:

- A weekly settlement from 29 December to 4 January that OP books in January splits in two: the December rows go to the section `Edellisen vuoden myynnit (siirtosaamiset)`, the January rows to the month's totals.
- It compares with the **OP booking date**, not the payout date in the reference. A payout made on 31 December but booked by OP on 2 January puts that settlement's December rows in the previous year, because the money reaches the bank in the new year.
- It applies to every non-payout row type, fees included. Fees are split by the date of their own `Palkkiot vähennetty` row. If MobilePay ever deducted fees once per settlement instead of daily, a cross-year settlement's fees would go entirely to that row's year; this is accepted, because fees still come from one source only.
- The logic is general, not tied to January, but in practice it only triggers in January.

The previous-year section shows the same cards as the current one (totals, reference split, refunds, voucher lines), and its bank line is `Netto (siirtosaamisia vastaan)`: the January bank payment that clears the [siirtosaamiset](Glossary#siirtosaamiset). Together, the two buckets add up to the removed statement rows, which the page shows as a reconciliation line: `Kuukauden netto X + edellisen vuoden netto Y = Z. Tiliotteen MobilePay-rivit yhteensä Z.`

> **Assumption: the fiscal year is the calendar year.** The rule compares calendar years and has no setting. An association whose fiscal year ends at another time must not use the previous-year split as it is; the user guide tells such users to split at their own fiscal year end by hand. Supporting another fiscal year would mean a setting for the fiscal year's first day and comparing fiscal-year indices instead of `slice(0, 4)` in `reconcile.ts`, plus tests for a settlement that straddles that day.
