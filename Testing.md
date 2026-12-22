# Testing

The tests are [Vitest](https://vitest.dev) unit tests in a node environment. They cover all of `src/domain/` (every rule on these wiki pages), the routing, the guide's Markdown rendering, and the documentation itself. The DOM views are not unit-tested; check UI changes in the running app (see [Build and release](Build-and-Release#development)).

## Running

```sh
npm test                     # vitest run: every src/**/*.test.ts once
npm run test:watch           # re-runs on change
npx vitest run src/domain/bookkeeping/reconcile.test.ts   # one file
npx vitest run -t "saldo"    # tests whose name matches
npm run typecheck            # tsc --noEmit (strict, noUncheckedIndexedAccess)
npm run build                # typecheck + production build
```

A change is ready when `npm run typecheck && npm test && npm run build` passes. [CI](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/.github/workflows/ci.yml) runs exactly these on every push to `main` and every pull request (Node 24, `npm ci`). The release workflow runs typecheck and tests again before building.

The Vitest configuration is in [`vite.config.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/vite.config.ts) (`include: ['src/**/*.test.ts']`, `environment: 'node'`). Tests import Markdown and images through Vite (`?raw`, `import.meta.glob`), not through Node's file system.

## What each test file covers

### Kirjanpito (`src/domain/bookkeeping/`)

| File | Covers |
|---|---|
| `csv.test.ts` | UTF-8 with BOM and `,`; Windows-1252; quoted commas, `""` and line breaks; byte ranges that slice back to each record; a last record without a terminator; column matching (case, spaces, BOM) and missing columns |
| `values.test.ts` | Amounts in [OP](Glossary#op) and MobilePay form, rejecting anything else; Finnish and ISO dates, rejecting impossible ones; display and clipboard formatting |
| `settings.test.ts` | The documented defaults; reading the sales point and date from a reference; a bad stored pattern never throws; comparison keys; validation of every field, duplicate type names; tolerant parsing field by field |
| `statement.test.ts` | Recognising a payout (also with the payer `VIPPS AS`), suspect rows (unknown payer, other explanation), ordinary rows, the outgoing payment to Vipps MobilePay, the date range, a statement without rows, errors with line numbers, missing columns |
| `report.test.ts` | Source and byte range per row; `Viesti` required with the download instruction; other missing columns first; type mapping (case-insensitive, trimmed); decimal point and quoted fields; payout reference and date; several sales points per file; errors with line numbers; name and phone never exposed; the de-duplication key |
| `settlements.test.ts` | Daily, weekly and monthly payouts with the same logic; newest-first files; a slice that chains both ways (ordered by date, or an error); a broken chain and its row; a gap between files for one sales point only; a report starting mid-period; negative-saldo days rolling into the next settlement; top-up, credit note, correction and unknown rows inside a settlement; sum mismatch; the open period at the end; overlapping files and duplicates; combined plus separate files; fees counted once |
| `reconcile.test.ts` | Matching by reference; exactly the settlements on the statement; missing, difference, check and incomplete statuses; the voucher always balancing; unknown types; the reference split and its absence; refunds each on their own line; Maksulinkit names; the cross-year weekly settlement split per row; unpaid rows; top-up and unknown-type notes; fees from `Palkkiot vähennetty` only; suspects |
| `clean.test.ts` | Removing only the given records; a missing final newline; nothing removed; BOM and blank lines; the file name |
| `attachment.test.ts` | Header and rows byte for byte; newest-first order kept; a combined report filtered; overlapping reports; files without a final newline; LF and CRLF seams; the unterminated row's own line ending; mixed headers refused; the file name; name and phone copied |
| `index.test.ts` | File kind detection; a whole month end to end; duplicates; a second statement; unknown files; missing-column lists; the outgoing Vipps payment kept; every gate condition ([Download gate](Download-Gate#tests)); a statement without MobilePay rows; notices; a multi-month statement; attachments per sales point, their sums, the cross-year case, index alignment, none while the gate is closed, the format error |
| `fixtures.test.ts` | The fixture builders themselves: a consistent ledger, the reference, carrying a non-positive saldo, Windows-1252 with CRLF, omitted columns and newest-first |

### Maksuvalvonta (`src/domain/taxman/`)

| File | Covers |
|---|---|
| `events.test.ts` | Grouping links by reference (normalised), prices in cents, the name rule and its fallback, `linkUrl` only with one price, links without a reference or due date, selectability against today, the checked status, the order, the download range |
| `payments.test.ts` | Incoming [OP](Glossary#op) payments with payer, message and archive id; outgoing rows and payouts skipped; record index = parsed row; `op#` and `mp#` ids; several statements; de-duplication; MobilePay sales and refunds, skipped and unknown types; the missing customer name column; unknown and unreadable files with Kirjanpito's messages; the coverage note; the sort order; `fnv1a` |
| `xlsx.test.ts` | Shared and inline strings, rich text without phonetic runs, entities and `_xHHHH_` escapes, cells by reference and padding, formula strings, booleans and numbers, the first sheet through the relationships, empty rows, duplicate headers, namespace prefixes, non-zip and broken files |
| `registrations.test.ts` | Joined and separate name sources, payer names, registrant ids and duplicate e-mails, the empty-name warning, added-up price columns, an unmapped (blank) answer never 0 € and a typed 0 €, readiness and the price confirmation, a Windows-1252 CSV read like the XLSX, duplicate CSV headers, unreadable files |
| `mapping.test.ts` | Role suggestions from Finnish and English headers, login columns, the anonymous note, price column and price suggestions (never for a blank answer or 0 €), a single price, unconfirmed fresh suggestions, `completeMapping` and the confirmation, typed amounts not confirming (R21), role changes, `pricesComplete`, templates chosen by headers and never holding prices, the column preview |
| `names.test.ts`, `references.test.ts` | Word sets (case, accents, digits, hyphens, duplicates); the certain, likely, weak and none tiers, a one-word name never certain; references inside text, not inside longer numbers, several found |
| `match.test.ts` | The amount statuses; stage 1 (automatic only for a certain, unique pair with the own reference, ties, the amount rule, covered registrants); stage 2 (windows, OP price multiples, the unmatched list, other sales points); cross-assignment; decisions (assign, reject, resolve, undo, stale decisions, the smaller reference winning, a rejection preventing automatic assignment, the rejected list, conflicting decisions); totals, including the multi-reference and resolved payments beside received; several references; the same result in any input order |
| `messages.test.ts` | The BCC line, the tab-separated list, registrants without e-mail, event and person message values |
| `store.test.ts` | Adding, replacing and removing decisions; clearing one event; pruning unknown references; storing only price values with an amount, the confirmation and the suggested values; tolerant parsing, including legacy mappings and their automatic blank 0 €; the JSON round trip |
| `settings.test.ts` | The defaults and the bilingual templates, tolerant parsing, the effective sales point and its notice (a never-chosen one is not a replacement), validation |
| `index.test.ts` | `runTaxman` end to end: a whole event, without OP, without MobilePay, without any file, unknown files, events that are not ready, unselected events, stored decisions |

All of these use the builders in [`taxman/fixtures.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/fixtures.ts) (see [Fixtures](#fixtures)) and invented names only.

### The rest

| File | Covers |
|---|---|
| `src/domain/amount.test.ts`, `reference.test.ts`, `iban.test.ts`, `payment.test.ts`, `template.test.ts`, `instructions.test.ts`, `format.test.ts` | Maksulinkit: amounts, the 7-3-1 reference check digit, IBAN and BIC, the payment URL, the instruction template engine, the default instructions, formatting |
| `src/domain/saved-link.test.ts` | Saved links: migrating old links (`id`, `start`, `status`), the start date check, re-saving keeping the id and status, `setStatus` |
| `src/domain/settings.test.ts` | Settings validation; the settings file round trip, version 3 with Maksuvalvonta, version 2 and version 1 getting the defaults, files of the predecessor app, rejecting non-settings, no decisions in the file |
| `src/routing.test.ts` | Hash → route, including `#/ohje/<id>` |
| `src/ui/help/render.test.ts` | GitHub-compatible heading slugs; link, image and blockquote rendering; the table of contents; `APP_VERSION` equals `package.json` |
| `src/docs.test.ts` | The documentation, see below |

## The documentation test

[`src/docs.test.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/docs.test.ts) keeps the user guide and this wiki in step with the app.

- **`covers every user-facing message`:** every fragment in `MESSAGES` must appear in `docs/kayttoohje.md`. The list holds a stable fragment of every message the app shows (blocks, warnings, notices, field errors, error toasts). It does not discover new messages by itself; adding the fragment is part of adding a message ([Development](Development#user-facing-messages)).
- **The guide's structure:** it opens with "Miksi tämä sovellus on olemassa?" and the "Käytä omalla harkinnalla" notice (a blockquote that links to the Issues page and the licence).
- **The guide's links and images:** every `(#id)` link matches a heading slug, every image is an existing `../public/ohje/*.png`, and every "Ohje" link in `index.html` points to an existing section (`maksulinkit`, `kirjanpito`, `maksuvalvonta`).
- **The names:** the guide, `index.html`, the app's sources (except comments in `src/domain/bookkeeping/`) and the wiki use the Finnish names. The guide may use the old app name only in its update section, and the wiki only as "MobilePay Helper 1.2.0".
- **Updating from MobilePay Helper 1.2.0:** the values installed copies depend on ([Build and release](Build-and-Release#values-that-must-not-change)) the warning about deleting the data, which the guide and the release notes must give before they tell the user to remove the old app, and the separate tag name of a manual test build.
- **The wiki:**
  - exactly the planned pages exist, and `Home.md` starts with the overwrite warning;
  - every `Page.md` / `Page.md#anchor` / `#anchor` link resolves to a page and a heading slug, and every `images/…` file exists;
  - every link to `https://github.com/jerealeksanteri/mobilepay-helper/blob/main/<path>` (or `tree/main`) names a file or folder that exists, so source links do not rot silently;
  - the sidebar lists every page;
  - on every page except the Glossary and the sidebar, the first mention of each [Glossary](Glossary) term (outside headings and code) is a link to that term.
- **No real-looking data** in the guide or the wiki: every isolated run of 5–6 digits must be 12345, 23456 or 34567, and the only IBAN is the test IBAN `FI21 1234 5600 0007 85`. Write amounts with a decimal comma and dates with dots so they never look like a sales point number.

## The wiki link rewrite

[`scripts/wiki-links.test.sh`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/scripts/wiki-links.test.sh) checks [`scripts/wiki-links.sh`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/scripts/wiki-links.sh), which turns `Page.md` and `Page.md#anchor` links into wiki links and leaves absolute, `mailto:`, `images/` and in-page links alone. Run it with `bash scripts/wiki-links.test.sh`. The wiki workflow runs it before every publish.

## Fixtures

[`src/domain/bookkeeping/fixtures.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/bookkeeping/fixtures.ts) builds files as bytes, with invented data only:

- `opCsv(rows, { eol, encoding, trailingEol })`: an OP statement with the ten columns, `;`-separated, optionally CRLF, Windows-1252 or without a final newline.
- `mpCsv(rows, { bom, newestFirst, quoteAll, omit })`: a MobilePay report with the 21 columns, `,`-separated, RFC 4180 quoting where needed; options for a BOM, reversed order, quoting every field and leaving columns out (for example `Viesti`).
- `ledger(salesPoint, days, { name, payoutEvery })`: a consistent ledger: each day's sales, refunds and extra rows, one fee row per day (30 cents per sale), and a payout after every `payoutEvery` days when the balance is positive (otherwise after the next day that ends positive). Every row has a correct `Saldo`. The customer is always "Testi Asiakas".
- `mobilePayRef(salesPoint, isoDate)`: the default reference in its report form and its grouped bank form (with a fixed check digit, since nothing validates it).

[`src/domain/taxman/fixtures.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/fixtures.ts) adds Maksuvalvonta's builders:

- `formsXlsx(header, rows, { inlineStrings, richText, numbers, emptyTrailingRows, sheetPath })`: a Forms-like XLSX built with fflate's `zipSync` (shared or inline strings, rich text with a phonetic run, numeric cells, a sheet at another path);
- `formsCsv(header, rows, { encoding, delimiter })`: the same as CSV, UTF-8 or Windows-1252;
- `taxOpCsv(rows)`: an OP statement like `opCsv`, but the caller sets the archive id;
- `registrant`, `payment` and `taxEvent`: domain objects with sensible defaults (event 1834 "Pikkujoulut", 15,00 €).

MobilePay reports for Maksuvalvonta are built with `mpCsv`, which already takes a customer name and a PSP reference.

Use only the sales points 12345, 23456 and 34567 in tests and fixtures.

## Help fixtures and the guide's screenshots

The screenshots in [`public/ohje/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/public/ohje) are made from invented files, so they can be retaken whenever the UI changes.

`npm run help:fixtures -- [out-dir]` runs [`scripts/help-fixtures.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/scripts/help-fixtures.ts) with `tsx` and writes these files to `out-dir` (default `./help-fixtures/`, which is git-ignored; never commit it):

- `tiliote.csv`: a December 2026 statement with the payouts of three sales points (12345 Tapahtumat and 23456 Kioski weekly, 34567 Jäsenmaksut every two weeks) and a few ordinary rows;
- `mobilepay-raportti.csv`: one combined report starting eight days before December, so December's first settlements are complete;
- `mobilepay-raportti-kesken.csv`: the same, but sales point 12345 starts on 4 December, so its first December settlement is incomplete and the download is blocked;
- for Maksuvalvonta, two invented events, 1834 "Pikkujoulut" (15,00 € / 20,00 €) and 1847 "Sitsit" (12,00 €): `taxman-mobilepay.csv` (the event payments of 12345 Tapahtumat), `taxman-tiliote.csv` (two transfers), `ilmoittautumiset-pikkujoulut.xlsx` and `ilmoittautumiset-sitsit.xlsx` (Forms-like exports), and `taxman-linkit.json` (the saved links to put into `localStorage`, see below).

The script is not covered by `npm run typecheck` (`tsconfig.json` includes only `src`); `tsx` strips its types without checking them.

To retake the screenshots:

1. Run `npm run help:fixtures` and `npm run dev`.
2. In a clean browser profile (empty `localStorage`), complete the first-launch setup with: name "Esimerkkiyhdistys ry", IBAN `FI21 1234 5600 0007 85`, sales points 12345 "Tapahtumat", 23456 "Kioski" and 34567 "Jäsenmaksut". Choose the light theme.
3. Use a 1280 px wide viewport and take the screenshots the guide uses: `aloitusvalikko.png` (start menu), `asetukset.png` (settings), `link-generator.png`, `kirjanpito-tiedostot.png` (after dropping `tiliote.csv` and `mobilepay-raportti.csv`), `kirjanpito-yhteenveto.png` (summary), `kirjanpito-myyntipaikka.png` (a sales point card), and `kirjanpito-estetty.png` (with `mobilepay-raportti-kesken.csv` instead).
4. For Maksuvalvonta, put the saved links into storage before opening `#/maksuvalvonta`: in the browser console (or with the Playwright `browser_evaluate` tool) run `localStorage.setItem('mph-saved-links-v1', <contents of taxman-linkit.json>)` and reload. The script dates the events relative to the day it runs, so both due dates have passed. A link's `amount` must be a number (euros); a string makes the link silently dropped. Then select both events, drop `taxman-mobilepay.csv` and `taxman-tiliote.csv`, and drop each event's XLSX on its own target. Take `taxman-valinta.png` (the event list and the download range) and `taxman-mappays.png` (the Pikkujoulut mapping with the suggested prices, their "ehdotus" badges, "Vahvista summat" and the preview, before confirming). Then select **Vahvista summat** for Pikkujoulut (a two-price event is not checked before that) and take `taxman-tulokset.png` (the Pikkujoulut result card). Clear `mph-taxman-v1` first if an earlier session left decisions or mappings.
5. Keep each PNG at most 1280 px wide and ideally under 200 KB. Crop by sizing the viewport to the area you want: `sips -c` crops around the centre and ignores `--cropOffset`. `sips -Z 1280 <file>` scales down.
6. Look at every image before committing: the tests check the Markdown for real-looking numbers, not the pixels.

**Playwright caveat.** If you drive the browser with the Playwright MCP server (as the current screenshots were made), it writes files only inside its allowed roots, which need not include your working copy or worktree; the screenshots landed in a `.playwright-mcp/` folder elsewhere. Save them there and copy them into `public/ohje/`. Alternatively, `browser_run_code_unsafe` with `page.screenshot({ path, clip })` writes to an absolute path (for example a scratch folder outside the repository) and can clip one card or panel of a long page. `.playwright-mcp/` is git-ignored; do not commit it, and delete stray copies afterwards.
