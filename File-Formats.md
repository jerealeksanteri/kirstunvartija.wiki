# File formats

Kirjanpito reads two kinds of CSV file: the [OP](Glossary#op) account statement ([tiliote](Glossary#tiliote)) and the MobilePay settlement report. Maksuvalvonta reads the same two, plus an MS Forms registration export ([below](#ms-forms-registration-export)). Neither vendor publishes a byte-level specification of these exports, so this page combines the vendors' documentation (linked under [Sources](#sources)) with what was observed in real exports. **No real data is committed**: every example below is invented, with sales points 12345, 23456 and 34567 and the test IBAN.

Every column name on this page is a setting (see [Settings](Settings)). The names below are the defaults.

## How both files are read

[`csv.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/csv.ts) reads both kinds the same way; the code never asks which kind a file is before reading it.

| Aspect | Rule in the code |
|---|---|
| BOM | A UTF-8 BOM (`EF BB BF`) is noted and skipped; the bytes stay in the original for byte-exact outputs. |
| Encoding | Strict UTF-8 first. If the bytes are not valid UTF-8, the file is decoded as Windows-1252. This applies to both kinds. |
| Delimiter | Whichever of `;` and `,` occurs more often outside quotes on the first line; a tie gives `,`. |
| Quoting | RFC 4180. A field that starts with `"` is quoted; inside it, `""` is a quote and the delimiter and line breaks are data. A `"` in the middle of an unquoted field is kept as a character. |
| Records | A record ends at LF or CRLF outside quotes. A lone CR is data. A record whose line has no terminator (the end of the file) is still a record. |
| Blank lines | Skipped (not records), but their bytes stay in the file. |
| Header | The first record. Names are trimmed; matching is case-insensitive and ignores a BOM. Column order does not matter, and extra columns are ignored. |
| Byte ranges | Every record keeps `byteStart`/`byteEnd` in the original bytes, the line terminator included. See [Byte-exact outputs](Byte-Exact-Outputs). |

Values are parsed in [`values.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/values.ts), into integer cents and ISO dates:

- **Amounts:** optional `+` or `-`, digits, optionally grouped in threes with a space or a no-break space, then optionally `.` or `,` and one or two decimals. `+0,9` becomes 90 cents, `-12,50` −1 250 cents and `-133.60` −13 360 cents. Anything else (`1.234,50`, `12,345`, text, an empty cell) is unreadable.
- **Dates:** `dd.mm.yyyy` (two-digit day and month) or `yyyy-mm-dd`, the latter optionally followed by ` hh:mm:ss`. The date must exist in the calendar. Either form is accepted in either file.

An unreadable amount or date makes the whole file unusable, with the column, the value and the physical line number in the message (see [Recognition rules](Recognition-Rules#file-kind)).

## OP account statement

Observed in real exports (no data committed): OP's online bank exports the account's transactions as a semicolon-separated file with one header line.

| Column | Example (invented) | Used for |
|---|---|---|
| `Kirjauspäivä` | `01.10.2026` | The row's booking date: the statement range, the previous-year split |
| `Arvopäivä` | `30.09.2026` | Recognising the file only |
| `Määrä EUROA` | `+133,60` | The amount; explicit sign, decimal comma, sometimes one decimal (`+0,9`) |
| `Laji` | `710` | Recognising the file only (a numeric transaction code) |
| `Selitys` | `VIITESIIRTO` | Recognising MobilePay rows |
| `Saaja/Maksaja` | `VIPPS MOBILEPAY AS,` | Recognising MobilePay rows (note the observed trailing comma); Maksuvalvonta: the payer's name |
| `Saajan tilinumero ja pankin BIC` | (blank or a space for payouts) | Recognising the file only |
| `Viite` | `2000 12345 001DD MMYYC` | The [tilitysviite](Glossary#tilitysviite) of a payout, see below; Maksuvalvonta: a [vakioviite](Glossary#vakioviite) in an incoming transfer |
| `Viesti` | Bank transfer details | Recognising the file only; Maksuvalvonta: the transfer's message |
| `Arkistointitunnus` | The bank's archive id | Recognising the file only; Maksuvalvonta: the payment id |

All ten columns must be present for the file to count as a statement; Kirjanpito reads five per row, and Maksuvalvonta three more for incoming payments ([Payment tracking](Payment-Tracking#reading-the-payment-files)).

- **Encoding:** not verified; the design spec records it as unconfirmed. The code tries UTF-8 and falls back to Windows-1252, and the cleaned statement keeps the original bytes either way.
- **Line endings and the final newline:** whatever the file has. The cleaned statement keeps them byte for byte.
- **A MobilePay payout row** has `Selitys` `VIITESIIRTO`, the payer `VIPPS MOBILEPAY AS,` and a positive amount. Its `Viite` is the report's tilitysviite without the leading zero, grouped in fives from the right: `02` + the 8-digit short number + `001` + `DDMMYY` + a check digit becomes `2000 12345 001DD MMYYC` for sales point 12345. (The wiki's real-data test forbids writing a concrete grouped example; [`fixtures.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/fixtures.ts) builds them with `mobilePayRef`.) Its `Viesti` holds the instant transfer details, the payer's reference and "Alkuperäinen maksaja: Vipps MobilePay"; the app does not read it.
- **The bank's booking date** of a payout comes after MobilePay's payout row: one day later in the observed example, and Vipps MobilePay says the transfer can take days depending on the bank networks and the agreed payout delay. So a payout scheduled on 31 December can be on January's statement.
- **An outgoing payment to Vipps MobilePay** (paying a [saldon korotus](Glossary#saldon-korotus) invoice) has the same payer name but an ordinary invoice reference, so it is not a payout (see [Recognition rules](Recognition-Rules)).

The header line, exactly as the default settings expect it:

```
Kirjauspäivä;Arvopäivä;Määrä EUROA;Laji;Selitys;Saaja/Maksaja;Saajan tilinumero ja pankin BIC;Viite;Viesti;Arkistointitunnus
```

## MobilePay settlement report

The report is downloaded from the Vipps MobilePay business portal (Reports). The CSV is the same as the "Details" sheet of the Excel report. With the Finnish portal it has these 21 columns; the English names are from the Vipps MobilePay settlements documentation.

| Finnish column (default setting) | English name | Read by the app |
|---|---|---|
| `Myyntipaikka` | Sales unit | Yes: the sales point's name, when Maksulinkit does not have one |
| `MSN/MobilePay-lyhytnumero` | MSN/MobilePay number | Yes: the [lyhytnumero](Glossary#lyhytnumero) (leading zeros dropped). [Renamed](#the-short-number-column-from-12-january-2027) on 12 January 2027 |
| `Maa` | Country | No |
| `Maksuratkaisu` | Payment solution | No |
| `Aika` | Time | No (`yyyy-mm-dd hh:mm:ss`) |
| `Kirjauspäivä` | Booking date | Yes: MobilePay's [kirjauspäivä](Glossary#kirjauspäivä) for the row |
| `Tyyppi` | Type | Yes: the row type, see below |
| `Summa` | Amount | Yes: the only amount the app uses |
| `Saldo` | Balance | Yes: the running balance after the row |
| `Palkkio` | Fee | **Never** (see [palkkio](Glossary#palkkio)) |
| `Nettosumma` | Net amount | **Never** |
| `Valuutta` | Currency | No |
| `Asiakkaan nimi` | Customer name | Kirjanpito: **never** read, copied only as raw bytes into the voucher attachment. Maksuvalvonta: the payer's name (column name is a Maksuvalvonta setting) |
| `Asiakkaan puhelinnumero` | Customer phone number (masked) | **Never** read; as above |
| `Viesti` | Message | Yes: the payer's message, which holds the [vakioviite](Glossary#vakioviite) |
| `Kategoria` | Category | No |
| `PSP-viite` | PSP reference | Kirjanpito: no. Maksuvalvonta: the payment id (column name is a Maksuvalvonta setting) |
| `Tilaustunnus/Viite` | Order ID/Reference | Yes: the tilitysviite on the payout row |
| `Maksunumero` | Payout number | No |
| `Maksutili` | Payout bank account | No |
| `Suunniteltu maksupäivä` | Scheduled payout date | Read into the model, not used in any rule |

- **`Viesti` exists only** when the report is downloaded with [Henkilökohtaiset tiedot](Glossary#henkilökohtaiset-tiedot) selected. Without it the file is still recognised as a report and then rejected with a message that says how to download it again. The same holds for `Asiakkaan nimi`, which Maksuvalvonta needs. `PSP-viite` was observed in the report's header; its uniqueness per payment is taken from the Vipps MobilePay Report API documentation (see [Payment tracking](Payment-Tracking#payment-ids-and-duplicates)) and still has to be confirmed from a real report at structure level.
- **Encoding:** UTF-8, possibly with a BOM; both are handled.
- **Delimiter:** `,`. **Decimal separator:** `.` (`-133.60`). **Quoting:** fields may be quoted, and a quoted field can contain commas, doubled quotes (`""`) and line breaks (RFC 4180). A free-text `Viesti` can contain all of them.
- **Dates:** `Kirjauspäivä` and `Suunniteltu maksupäivä` are `yyyy-mm-dd`.
- **Sales points:** one file can hold one or many sales points. The user can download one combined file or one per sales point, and mix them.
- **Order:** oldest first or newest first; the app derives the order from the saldo chain (see [Settlements and reconciliation](Settlements-and-Reconciliation#the-saldo-chain)).
- **Date range:** chosen freely in the portal, for example from the start of the year. Ranges may overlap.

An invented report with one day of one sales point: two sales, the day's fees and the payout.

```
Myyntipaikka,MSN/MobilePay-lyhytnumero,Maa,Maksuratkaisu,Aika,Kirjauspäivä,Tyyppi,Summa,Saldo,Palkkio,Nettosumma,Valuutta,Asiakkaan nimi,Asiakkaan puhelinnumero,Viesti,Kategoria,PSP-viite,Tilaustunnus/Viite,Maksunumero,Maksutili,Suunniteltu maksupäivä
Tapahtumat,12345,FI,MobilePay,2026-10-01 12:00:00,2026-10-01,Toteutunut,15.00,15.00,-0.30,14.70,EUR,Testi Asiakas,+358 40 000 0000,1834,,12345-2026-10-01-1,,,,
Tapahtumat,12345,FI,MobilePay,2026-10-01 12:01:00,2026-10-01,Toteutunut,20.00,35.00,-0.30,19.70,EUR,Testi Asiakas,+358 40 000 0000,"Kiitos, nähdään!",,12345-2026-10-01-2,,,,
Tapahtumat,12345,FI,,2026-10-01 23:59:00,2026-10-01,Palkkiot vähennetty,-0.60,34.40,,,EUR,,,,,fees-2026-10-01,,,,
Tapahtumat,12345,FI,,2026-10-01 23:59:59,2026-10-01,Maksu suunniteltu,-34.40,0.00,,,EUR,,,,,payout-2026-10-01,02000123450010110269,1,,2026-10-02
```

### Row types

The report is the sales point's ledger: every row changes the balance by its `Summa`, and `Saldo` is the balance after the row. The `Tyyppi` values below are the Finnish portal's names; [`Toteutunut`](Glossary#toteutunut) was confirmed from a real report, `Hyvityslasku` and `Korjaus` from MobilePay's guidance (per the design spec). The English entry type is the probable counterpart in the Vipps MobilePay Report API; Vipps MobilePay does not publish the mapping, so it is an inference.

| `Tyyppi` (setting) | Probable API entry type | Meaning | `Summa` |
|---|---|---|---|
| `Toteutunut` (sale) | `capture` | A completed payment | Positive, gross |
| `Hyvitys` (refund) | `refund` | A [hyvitys](Glossary#hyvitys) to the customer | Negative |
| `Palkkiot vähennetty` (fees) | `fees-retained` | The day's fees taken from the balance, once a day ([Palkkiot vähennetty](Glossary#palkkiot-vähennetty)) | Negative |
| `Maksu suunniteltu` (payout) | `payout-scheduled` | The payout to the bank ([Maksu suunniteltu](Glossary#maksu-suunniteltu)); `Saldo` returns to zero | Negative (minus the payout) |
| `Laskutettu saldon korotus` (top-up) | `top-up` | MobilePay invoices a negative balance; no bank payout | Positive |
| `Hyvityslasku` (credit note) | `credit-note` | A [Hyvityslasku](Glossary#hyvityslasku) against an earlier invoice | ± |
| `Korjaus` (correction) | `correction` | A manual [Korjaus](Glossary#korjaus) by MobilePay | ± |
| anything else | — | Unknown: counted in the reconciliation, shown separately, flagged as needing action | ± |

Vipps MobilePay says new entry types can appear without notice and that what matters is how the amount affects the balance. The app follows the same principle: an unknown type still moves the balance and is part of its settlement, so the sums stay right, and the user is told to find out what it is.

Observed facts the calculation relies on (see [Settlements and reconciliation](Settlements-and-Reconciliation)):

- `Saldo` of each row = `Saldo` of the previous row of the same sales point + its `Summa`.
- A settlement is every row after the previous `Maksu suunniteltu`, that row included. Booking dates do not decide it: with a negative balance no payout is made, and the next settlement covers several days. The payout interval can also be weekly or monthly.
- A fee appears twice: per payment in `Palkkio` and once a day as `Palkkiot vähennetty`. Only the latter changes the balance.

### Settlement reference

The default Finnish format of the payout reference is `02{short number, 8 digits}001{DD}{MM}{YY}{check digit}`, for example `02000123450010110269` for sales point 12345 paid out on 1 October 2026. Vipps MobilePay documents this format and says the merchant can change it in the business portal (on the sales unit's details page). The statement shows the same number without the leading zero, grouped. The app's default recognition pattern and comparison rules follow this format; see [Recognition rules](Recognition-Rules#settlement-reference).

### The short number column from 12 January 2027

Vipps MobilePay has announced that **from 12 January 2027** the CSV and Excel settlement reports change in Finland:

- the column `MSN/MobilePay-lyhytnumero` is renamed `MSN/Vipps-numero`, and in English `MSN/MobilePay number` is renamed `MSN/Vipps number`;
- in `Maksuratkaisu`, "MobilePay-lyhytnumero", "Mukautettu summa" and "Tuotekori" become "Vipps-numero", and "Vipps/Mobilepay and cards" becomes "Vipps and cards".

The day of the download decides the names, not the period that the report covers. Nothing else in the header changes: Vipps MobilePay's example files from before and after the change have the same 21 columns in the same order.

The app accepts both names of the column ([Recognition rules](Recognition-Rules#report-rows)). It does not read `Maksuratkaisu`, and leaves it out of the de-duplication key, so a row is the same row in both downloads.

## MS Forms registration export

Maksuvalvonta reads one registration export per event: the responses of the event's MS Forms form, downloaded as an Excel workbook (`.xlsx`) or saved as CSV. Forms does not document the export's layout; this section describes what the reader assumes. The real Finnish headers are still to be checked at structure level ([When formats change](When-Formats-Change#step-2-inspect-the-new-file-without-personal-data)); the mapping only suggests roles, and the user chooses them anyway, so a small difference breaks nothing.

| Column (as assumed) | Typical content | Suggested role |
|---|---|---|
| `Tunnus` / `ID` | The response number | `id` |
| `Aloitusaika`, `Valmistumisaika` / `Start time`, `Completion time` | Excel serial numbers (not converted) | `ignore` |
| `Sähköposti` / `Email` | The signed-in user's e-mail, or `anonymous` | `email` (login column) |
| `Nimi` / `Name` | The signed-in user's name | `name1` (login column) |
| `Viimeksi muokattu` / `Last modified` | A date | `ignore` |
| The form's own questions | Names, e-mail, membership, "payer, if different", … | By header, see [Payment tracking](Payment-Tracking#column-mapping) |

- **XLSX:** only the first sheet is read, every cell as text; the details are on [Payment tracking](Payment-Tracking#registration-files-and-the-xlsx-reader). The old binary `.xls` format is not supported.
- **CSV:** read with the same `readCsv` as the other files (UTF-8 or Windows-1252, `;` or `,`).
- **Header:** the first row. Names are trimmed; a repeated name gets a suffix (`Nimi (2)`). Blank rows are dropped.
- **Content:** the export holds personal data (names, e-mails, answers). It is never stored; only the headers and the chosen roles (and, per event, the price answer options with their amounts) are kept.

An invented example as CSV (the time columns are left out here, because their serial numbers would look like sales point numbers to the docs test):

```
Tunnus;Sähköposti;Nimi;Jäsenyys
1;matti.meikalainen@example.com;Matti Meikäläinen;Jäsen (15 €)
2;testi.asiakas@example.com;Testi Asiakas;Ei-jäsen (20 €)
```

## Kitsas

The association keeps its books in [Kitsas](Glossary#kitsas). Two parts of Kitsas matter here:

- **Importing the statement.** Kitsas recognises bank transactions from a PDF or CSV statement and matches payments to invoices by reference ([Kitsas: Tiliotteen kirjaaminen](https://kitsas.fi/docs/kirjaus/tiliote/)). The app hands Kitsas OP's own file minus the MobilePay rows, unchanged otherwise, so whatever Kitsas accepts from OP keeps working.
- **Importing entries from CSV** ([Kitsas: Vientien tuominen CSV-tiedostosta](https://kitsas.fi/docs/kirjaus/tuonti/)). Not used yet. The page says a file needs a header row (any names), may use a comma, semicolon or tab, and dates in `31.12.2018` or ISO form, and its example header is `Tosite,Päivämäärä,Nro,Tili,Debet,Kredit,Selite`. A future export of the voucher lines would produce this; it would need account numbers, which the app deliberately does not hold today.

## Sources

Checked on 17 December 2026; each link was opened and is about the topic named.

- Vipps MobilePay Developer Docs, [Settlements](https://developer.vippsmobilepay.com/docs/knowledge-base/settlements/): reports in the business portal, the Details sheet's columns (= the CSV), the Finnish settlement reference format and that it can be customised, daily/weekly/monthly payouts, no settlement while the balance is negative, the "Personal information" download option.
- Vipps MobilePay Developer Docs, [Entry type reference](https://developer.vippsmobilepay.com/docs/APIs/report-api/api-guide/entry-types/) (Report API): the ledger entry types, and that new types can appear without notice.
- Vipps MobilePay Developer Docs, [Overview of the settlement process](https://developer.vippsmobilepay.com/docs/APIs/report-api/api-guide/settlement-process/): the ledger balance, `payout-scheduled` resetting it to zero, negative balances and top-up invoices.
- Vipps MobilePay Help Centre, [Muutoksia raportteihin 12. tammikuuta 2027](https://help.vippsmobilepay.com/fi-FI/articles/report-changes-january-2027) and the [same page in English](https://help.vippsmobilepay.com/en-FI/articles/report-changes-january-2027), read on 25 December 2026: the column rename above. The Developer Docs page Settlements links to example CSV files from before and after the change.
- Kitsas documentation, [Kitsaan ohjeet](https://kitsas.fi/docs/), in particular [Tiliotteen kirjaaminen](https://kitsas.fi/docs/kirjaus/tiliote/) and [Vientien tuominen CSV-tiedostosta](https://kitsas.fi/docs/kirjaus/tuonti/).
- Observed in real exports (no data committed): the OP statement's columns and formats, the Finnish report's column names, `Tyyppi` values, encoding, delimiter, quoting and number format, and the trailing comma in the payer name. These observations are also recorded in the design spec [`2026-12-16-mobilepay-helper-design.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/superpowers/specs/2026-12-16-mobilepay-helper-design.md) (section "Lähdetiedostot").
- Not found: a public OP document describing the online bank's CSV export, and a public Vipps MobilePay page listing the Finnish `Tyyppi` names. Treat both as observations that can change.
