# When formats change

MobilePay and [OP](Glossary#op) can change their exports at any time, and neither publishes a byte-level specification ([File formats](File-Formats)). This page is the procedure for when that happens. The order matters: **settings first, then code**, and **never put a real file in the repository**.

## Recognising a format change

The app is built to stop rather than guess, so a change usually shows up as one of these:

| What the user sees | Likely change |
|---|---|
| `Tuntematon tiedosto. … Puuttuvat sarakkeet: …` for a file that used to work | A column was renamed or removed |
| `Raportista puuttuu Viesti-sarake …` although [Henkilökohtaiset tiedot](Glossary#henkilökohtaiset-tiedot) was selected | The message column was renamed, or the download option changed |
| `… ei voi lukea summaksi (rivi …)` or `… ei voi lukea päivämääräksi (rivi …)` | A number or date format changed |
| "Poistettu 0 MobilePay-riviä", "0 täsmää" and every payout ([tilitys](Glossary#tilitys)) listed under "muilta kuukausilta" — **the one silent failure** | The statement-side reference no longer matches `referencePattern` (OP changed the grouping or prefix, or the merchant customised the format in the portal). Such rows are neither MobilePay rows nor suspects, so they stay on the statement ([tiliote](Glossary#tiliote)) and the gate opens with 0 = 0. Fix the pattern in Settings |
| "Ei raportissa" for every payout, with reports present | The report-side `Tilaustunnus/Viite` no longer compares equal to the statement's `Viite` (format or comparison settings changed) |
| Payouts listed under "Tunnistamattomat rivit" | The payer name or the statement explanation changed |
| "Tuntematon rivityyppi" in a report | A new or renamed row type |
| "Raportista ei löytynyt tilityksiä" below a report | A renamed payout row type, or a report in another language |
| `Saldo ei täsmää …` or `Rivien järjestystä ei voi päätellä …` for untouched files | The order or the meaning of `Saldo` changed |
| Garbled ä and ö in names | The encoding changed |

Ask the user which file and what message, and get them to check the file's header row themselves. Do not ask them to send the file.

## Step 1: can settings fix it?

Most changes are renames, and every name the app relies on is a setting under Asetukset → Kirjanpito ([Settings](Settings#defaults)):

- column names of both files;
- the seven row type names;
- the payer names and the statement explanation;
- the settlement reference pattern ([tilitysviite](Glossary#tilitysviite)), and whether spaces and leading zeros are ignored when comparing.

If a setting fixes it, the user can work today: tell them the new value, or let them type it in. Then make the new value the default in the code, so new installations work too (see [Step 3](#step-3-change-the-code)). Remember that changing a default does not change existing users' stored settings; tell them to update the field or press "Palauta oletukset" and save.

One limit: each column has exactly one name. A run that mixes files from before and after a rename cannot be read with one setting. The user must download all reports again in the new format (and the voucher attachment refuses mixed headers anyway, see [Byte-exact outputs](Byte-Exact-Outputs#different-headers)).

## Step 2: inspect the new file without personal data

The report contains customers' names, partial phone numbers and messages; the statement contains names, accounts and messages. To see what changed, inspect the **structure** only: the encoding, delimiter, line endings, header names, row counts, the row type values and the *shape* of the other values. Never copy real values into an issue, a test or a commit.

The script below prints just that. Save it in the git-ignored `help-fixtures/` folder (so it can import the app's own CSV reader and can never be committed), and run it on the user's machine, or on yours with a file the user has given you for this purpose and that you delete afterwards:

```ts
// help-fixtures/inspect.ts — usage: npx tsx help-fixtures/inspect.ts <file.csv>
// Prints the structure of a CSV file, not its contents.
import { readFileSync } from 'node:fs';
import { readCsv } from '../src/domain/bookkeeping/csv';

/** Codes, not personal data: printed as they are. */
const VALUES = new Set(['tyyppi', 'laji', 'selitys', 'maa', 'valuutta', 'maksuratkaisu', 'kategoria']);
/** Names, messages, phone numbers, accounts: only counted. */
const PRIVATE = /nimi|puhelin|viesti|maksaja|saaja|tili|myyntipaikka|name|phone|message|account|unit/i;

const shape = (v: string) => v.replace(/\p{Lu}/gu, 'A').replace(/\p{Ll}/gu, 'a').replace(/\d/g, '9');
const top = (xs: string[]) =>
  [...xs.reduce((m, x) => m.set(x, (m.get(x) ?? 0) + 1), new Map<string, number>())]
    .sort((a, b) => b[1] - a[1])
    .slice(0, 8);

const bytes = new Uint8Array(readFileSync(process.argv[2]!));
const t = readCsv(bytes);
const text = new TextDecoder(t.encoding).decode(bytes);
const crlf = (text.match(/\r\n/g) ?? []).length;
console.log({
  encoding: t.encoding,
  bom: t.bom,
  delimiter: t.delimiter,
  records: t.records.length,
  crlf,
  lf: (text.match(/\n/g) ?? []).length - crlf,
  finalNewline: bytes[bytes.length - 1] === 0x0a,
});
console.log('fields per record:', top(t.records.map((r) => String(r.fields.length))));
t.header.forEach((name, i) => {
  const values = t.records.map((r) => (r.fields[i] ?? '').trim()).filter(Boolean);
  const what = VALUES.has(name.toLowerCase()) ? top(values) : PRIVATE.test(name) ? '(not shown)' : top(values.map(shape));
  console.log(`${i + 1}. ${name}: ${values.length} non-empty`, what);
});
```

For each column it prints the number of non-empty values and either the most common values (only for code-like columns such as `Tyyppi`, `Laji` and `Selitys`), nothing (for columns whose name suggests personal data), or the most common shapes, in which letters become `A`/`a` and digits `9`. That is enough to see a renamed column, a new row type, a comma where a point was, a new date format or a different encoding. Read the output before sharing it, and extend `PRIVATE` if a new column could hold personal data. Compare it with the same script's output for a file from `npm run help:fixtures`.

If the vendor documents the change (Vipps MobilePay announces report changes in its Help Centre; see [File formats](File-Formats#sources)), read that too, and link it from [File formats](File-Formats).

## Step 3: change the code

Change only what the inspection showed, and write the test first with invented data.

| Change | Code | Tests and fixtures |
|---|---|---|
| A renamed or new column | `DEFAULT_BOOKKEEPING` in `bookkeeping/settings.ts`; a new column also needs a field in `OpColumns`/`MpColumns` and a label in `src/texts/fi/settings.ts` and `src/texts/en/settings.ts` | `settings.test.ts` (`has the documented defaults`); `OP_HEADER` or `MP_COLUMNS` in `fixtures.ts`; detection tests in `index.test.ts` |
| A renamed customer name or phone column | `NOT_IN_KEY` in `report.ts`, so personal data stays out of the de-duplication key | `report.test.ts` (`does not expose customer name or phone`) |
| A renamed row type | `DEFAULT_BOOKKEEPING.types` | `fixtures.ts` writes type names literally (`ledger`), as does `scripts/help-fixtures.ts` (the `Maksu suunniteltu` filter); `report.test.ts` (`maps types from settings`) |
| A new row type that needs its own handling | `ReportRowType`, `MpTypes`, the defaults, the settings form, `reconcile.ts` (totals and voucher lines). Until then an unknown type is already counted and flagged | `settlements.test.ts`, `reconcile.test.ts` (`always balances the voucher`), `index.test.ts` |
| A new reference format | `referencePattern` default; keep the `myyntipaikka` group | `mobilePayRef` in `fixtures.ts`; `settings.test.ts` (reference helpers); `statement.test.ts` |
| A new number or date format | `parseCents` / `parseDate` in `values.ts` | `values.test.ts`, plus a whole-file case in `report.test.ts` or `statement.test.ts` |
| A new delimiter, quoting or encoding | `csv.ts` | `csv.test.ts`, and the byte-range test (`records byte ranges that slice back to the original record`): byte-exact outputs depend on it |
| A changed meaning of `Saldo` or the order of rows | `settlements.ts`; this is the foundation of every rule, so stop and re-read [Settlements and reconciliation](Settlements-and-Reconciliation) first | `settlements.test.ts` |

Then:

1. Keep the old format working if users may still have old files (for example a report downloaded before the change that covers the previous month), unless that makes the rules ambiguous. `matchColumns` accepts a list of names for a column; `reportColumnNames` in `bookkeeping/settings.ts` is the example.
2. Update the documentation in the same pull request: [File formats](File-Formats), [Settings](Settings) if a default changed, and both user guides (the sections Kirjanpito-osio and The Bookkeeping section, and any message that changed). New or changed messages also go into `MESSAGES` in `src/docs.test.ts` ([Development](Development#user-facing-messages)).
3. If the screenshots show the changed part, regenerate the help fixtures and retake them ([Testing](Testing#help-fixtures-and-the-guides-screenshots)).
4. Release a new version, and say in the release notes whether users must reset the Kirjanpito section.

## Example: the short number column renamed in January 2027

Vipps MobilePay announced that in reports downloaded from 12 January 2027 on, the column `MSN/MobilePay-lyhytnumero` is called `MSN/Vipps-numero` ([announcement](https://help.vippsmobilepay.com/fi-FI/articles/report-changes-january-2027)). Version 2.2.1 prepared for it:

- **Both names are accepted.** `SHORT_NUMBER_NAMES` in `bookkeeping/settings.ts` has the old and the new name in Finnish and in English. The default setting did not change, so nobody had to reset the Kirjanpito section, and a treasurer who had already typed the new name can still read old reports.
- **Rows are still recognised as the same.** The change also renames values in `Maksuratkaisu`. The app does not read that column, but it was part of the de-duplication key, so overlapping reports from before and after the change would not have joined. `NOT_IN_KEY` in `report.ts` leaves it out.
- **The voucher attachment** still needs one header: it is not built from an old and a new report ([Different headers](Byte-Exact-Outputs#different-headers)).
- **Versions before 2.2.1** list such a report as `Tuntematon tiedosto. … Puuttuvat sarakkeet: MSN/MobilePay-lyhytnumero.` There, set `Lyhytnumero` to `MSN/Vipps-numero` in Asetukset → Kirjanpito → MobilePayn raportti, or update the app.

