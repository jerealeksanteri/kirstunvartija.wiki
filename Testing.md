# Testing

The tests are [Vitest](https://vitest.dev) unit tests in a node environment. They cover all of `src/domain/` (every rule on these wiki pages), startup and saving with a real SQLite database, the routing, the guide's Markdown rendering, and the documentation itself. The database bridge has its own tests in Rust. The DOM views are not unit-tested; check UI changes in the browser preview, and what depends on the desktop in [the desktop app](#checking-the-desktop-app).

## Running

```sh
npm test                     # vitest run: every src/**/*.test.ts once
npm run test:watch           # re-runs on change
npx vitest run src/domain/bookkeeping/reconcile.test.ts   # one file
npx vitest run -t "saldo"    # tests whose name matches
npm run typecheck            # tsc --noEmit (strict, noUncheckedIndexedAccess)
npm run build                # typecheck + production build
cargo test --manifest-path src-tauri/Cargo.toml -p kirstunvartija-db --locked   # the database bridge
```

A change is ready when `npm run typecheck && npm test && npm run build` passes. [CI](https://github.com/jerealeksanteri/kirstunvartija/blob/main/.github/workflows/ci.yml) runs these and the Rust tests on every push to `main` and every pull request (Node 24, `npm ci`). The release workflow runs typecheck and both kinds of tests again before building.

The Vitest configuration is in [`vite.config.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/vite.config.ts) (`include: ['src/**/*.test.ts']`, `environment: 'node'`). Tests import Markdown and images through Vite (`?raw`, `import.meta.glob`), not through Node's file system.

## What each test file covers

### Kirjanpito (`src/domain/bookkeeping/`)

| File | Covers |
|---|---|
| `csv.test.ts` | UTF-8 with BOM and `,`; Windows-1252; quoted commas, `""` and line breaks; byte ranges that slice back to each record; a last record without a terminator; column matching (case, spaces, BOM, several accepted names) and missing columns |
| `values.test.ts` | Amounts in [OP](Glossary#op) and MobilePay form, rejecting anything else; Finnish and ISO dates, rejecting impossible ones; display and clipboard formatting |
| `settings.test.ts` | The documented defaults; reading the sales point and date from a reference; a bad stored pattern never throws; comparison keys; validation of every field, duplicate type names; tolerant parsing field by field |
| `statement.test.ts` | Recognising a payout (also with the payer `VIPPS AS`), suspect rows (unknown payer, other explanation), ordinary rows, the outgoing payment to Vipps MobilePay, the date range, a statement without rows, errors with line numbers, missing columns |
| `report.test.ts` | Source and byte range per row; `Viesti` required with the download instruction; other missing columns first; type mapping (case-insensitive, trimmed); decimal point and quoted fields; payout reference and date; several sales points per file; errors with line numbers; name and phone never exposed; the de-duplication key; the short number column under its names before and after 12 January 2027 |
| `settlements.test.ts` | Daily, weekly and monthly payouts with the same logic; newest-first files; a slice that chains both ways (ordered by date, or an error); a broken chain and its row; a gap between files for one sales point only; a report starting mid-period; negative-saldo days rolling into the next settlement; top-up, credit note, correction and unknown rows inside a settlement; sum mismatch; the open period at the end; overlapping files and duplicates; combined plus separate files; fees counted once |
| `reconcile.test.ts` | Matching by reference; exactly the settlements on the statement; missing, difference, check and incomplete statuses; the voucher always balancing; unknown types; the reference split and its absence; refunds each on their own line; Maksulinkit names; the cross-year weekly settlement split per row; unpaid rows; top-up and unknown-type notes; fees from `Palkkiot vähennetty` only; suspects |
| `clean.test.ts` | Removing only the given records; a missing final newline; nothing removed; BOM and blank lines; the file name |
| `attachment.test.ts` | Header and rows byte for byte; newest-first order kept; a combined report filtered; overlapping reports; files without a final newline; LF and CRLF seams; the unterminated row's own line ending; mixed headers refused; the file name; name and phone copied |
| `index.test.ts` | File kind detection; a whole month end to end; duplicates; overlapping reports from before and after 12 January 2027, and their missing attachment; a second statement; unknown files; missing-column lists; the outgoing Vipps payment kept; every gate condition ([Download gate](Download-Gate#tests)); a statement without MobilePay rows; notices; a multi-month statement; attachments per sales point, their sums, the cross-year case, index alignment, none while the gate is closed, the format error |
| `languages.test.ts` | The same month in Finnish and in English: equal sums, gate, voucher amounts and downloaded files; voucher labels in the chosen language; a MobilePay report in English read with the English names in the settings, refused with the default ones, and without its settlements when the row type of the settlement is left in Finnish; the note that names the row types missing from the settings, and the reports that do not get it |
| `fixtures.test.ts` | The fixture builders themselves: a consistent ledger, the reference, carrying a non-positive saldo, Windows-1252 with CRLF, omitted columns and newest-first |

### Maksuvalvonta (`src/domain/taxman/`)

| File | Covers |
|---|---|
| `events.test.ts` | Prices, sales points and `linkUrl` from the event's own links, titles with dates, the blocked reasons and selectability against today, the order, the download range, the sales points to download |
| `own-event.test.ts` | Which event a payment date belongs to; the reasons that keep a payment from being automatic, and their order |
| `same-reference.test.ts` | Several events on one [vakioviite](Glossary#vakioviite): the three rules, the sales point, not-ready and decided-elsewhere rules, used payments, and `every payment ends in exactly one place` over many combinations |
| `lifecycle.test.ts` | Checking and reopening an event: the status, the removed decisions, which payments are remembered as used, the collection cases that stay |
| `payments.test.ts` | Incoming [OP](Glossary#op) payments with payer, message and archive id; outgoing rows and payouts skipped; record index = parsed row; `op#` and `mp#` ids; several statements; de-duplication; MobilePay sales and refunds, skipped and unknown types; the missing customer name column; unknown and unreadable files with Kirjanpito's messages; the coverage note; the sort order; `fnv1a` |
| `xlsx.test.ts` | Shared and inline strings, rich text without phonetic runs, entities and `_xHHHH_` escapes, cells by reference and padding, formula strings, booleans and numbers, the first sheet through the relationships, empty rows, duplicate headers, namespace prefixes, non-zip and broken files |
| `registrations.test.ts` | Joined and separate name sources, payer names, registrant ids and duplicate e-mails, the empty-name warning, added-up price columns, an unmapped (blank) answer never 0 € and a typed 0 €, readiness and the price confirmation, a Windows-1252 CSV read like the XLSX, duplicate CSV headers, unreadable files |
| `mapping.test.ts` | Role suggestions from Finnish and English headers, login columns, the anonymous note, price column and price suggestions (never for a blank answer or 0 €), a single price, unconfirmed fresh suggestions, `completeMapping` and the confirmation, a typed 0 €, typed amounts not confirming (R21), role changes, `pricesComplete`, templates chosen by headers and never holding prices, the column preview |
| `names.test.ts`, `references.test.ts` | Word sets (case, accents, digits, hyphens, duplicates); the certain, likely, weak and none tiers, a one-word name never certain; references inside text, not inside longer numbers, several found |
| `match.test.ts` | The amount statuses; stage 1 (automatic only for a certain, unique pair with the own reference, ties, the amount rule, covered registrants); stage 2 (windows, OP price multiples, the unmatched list, other sales points); cross-assignment; decisions (assign, reject, resolve, undo, stale decisions, the first event winning, a rejection preventing automatic assignment, the rejected list, conflicting decisions); totals, including the multi-reference and resolved payments beside received; several references; the same result in any input order |
| `messages.test.ts` | The BCC line, the tab-separated list, registrants without e-mail, event, person and collection case message values, when a case's message has the link |
| `debts.test.ts` | Which registrant has which collection case: the same id and name, a changed id, shared e-mails, names that disagree, cases that fit nobody; who can be moved, the missing amount, the row's text, the card's counts, the question before a transfer |
| `store.test.ts` | Adding, replacing and removing decisions; clearing one event; two events of one reference kept apart; storing only price values with an amount, the confirmation and the suggested values; tolerant parsing, including legacy mappings and their automatic blank 0 €; the JSON round trip |
| `settings.test.ts` | The defaults and the bilingual templates, tolerant parsing, the effective sales point and its notice (a never-chosen one is not a replacement), validation |
| `index.test.ts` | `runTaxman` end to end: a whole event, without OP, without MobilePay, without any file, unknown files, events that are not ready, unselected events, stored decisions |
| `languages.test.ts` | Maksuvalvonta and Perintä in both languages of the app: the same statuses, sums, matches, suggestions and number of messages; a report in English; the same messages to the payers; a closed case that differs only in its note, and stored notes left as they are; English counts of one and many; the header of the copied list |

All of these use the builders in [`taxman/fixtures.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/fixtures.ts) (see [Fixtures](#fixtures)) and invented names only.

### The rest

| File | Covers |
|---|---|
| `src/texts/texts.test.ts` | Both languages have the same texts with the same values, none is empty, no English text has Finnish in it or is the Finnish one (except the listed ones), changing the language |
| `src/texts/sources.test.ts` | The sources: no Finnish string outside the text files (except the listed names and templates), no text read at module level, the texts imported only through `src/texts/index.ts` |
| `src/texts/early.test.ts` | No module reads a text while it loads |
| `src/domain/amount.test.ts`, `reference.test.ts`, `iban.test.ts`, `payment.test.ts`, `template.test.ts`, `instructions.test.ts`, `format.test.ts` | Maksulinkit: amounts, the 7-3-1 reference check digit, IBAN and BIC, the payment URL, the instruction template engine, the default instructions, formatting |
| `src/domain/languages.test.ts` | Maksulinkit and the move from the old version in both languages of the app: the payment link, the saved link, the default instructions and the moved data are the same |
| `src/domain/debts.test.ts` | Perintä's cases ([perintätapaus](Glossary#perintätapaus)): adding without duplicates, contacts and their dates, changing the amount and the note, closing with and without the mark in Maksuvalvonta, the preselected message, the two groups and their order |
| `src/domain/catalogue.test.ts` | Adding, changing, archiving and deleting vakioviitteet and events, every error text, attaching direct links, what goes with a deleted event (its collection cases too), order and names |
| `src/domain/links.test.ts` | What a link can be for, the form's fields from the target, saving the same link again, deleting and undoing, the saved list's rows |
| `src/domain/transfer.test.ts` | The transfer file's vakioviitteet, events and links: the round trip, nothing from Maksuvalvonta or Perintä in the file, an import that keeps the cases, every invalid row, merging without changing what is there, the same file in both languages of the app |
| `src/domain/legacy/saved-link.test.ts`, `group.test.ts`, `migrate.test.ts` | The move from the old version: reading old links, one event per reference, direct links, decisions and mappings under the event, what cannot be moved, the notice |
| `src/services/startup.test.ts` | Every way to start: first launch, the move, each point where it can be interrupted, a missing, locked, newer or damaged database, the choices, the report |
| `src/services/store.test.ts`, `queue.test.ts` | One update is one batch, the order of writes, failure and retry, memory and database equal afterwards |
| `src/services/preview.test.ts` | The browser preview's data over a reload |
| `src/services/db/db.test.ts`, `tauri.test.ts` | The schema, the upgrade of a version 1 database, reading and writing every table, a closed case leaving nothing behind, batches that run twice, rows that cannot be read; the calls to the bridge and its errors |
| `src/ui/confirm.test.ts` | One question at a time, the tick box; no source file uses the browser's own dialogs ([Architecture](Architecture#questions-to-the-user)) |
| `src/services/printing.test.ts` | What printing needs on macOS: the permission and the page margins. The print dialog itself is not tested |
| `src/services/language.test.ts` | The language to start in: the stored choice, an earlier use, the system's language, an unknown value, the second start, no `localStorage` |
| `src/ui/language-switch.test.ts` | Changing the language: what would be lost, the questions, a refusal, waiting for the saving, a failed write, a choice that cannot be stored, what the switch shows |
| `src/ui/unsaved.test.ts` | When a form has unsaved changes: a changed value, a changed tick, a removed row, a value typed back, a half-typed date, changes that the app makes itself |
| `src/ui/reading.test.ts` | Which files are still being read: several batches, a failed one, a dropped one |
| `src/ui/bookkeeping/intake.test.ts` | Kirjanpito's files: the order, replacing a file or the statement, a question that is still open, clearing, files that are still being read |
| `src/ui/app-icon.test.ts` | The app icon on every accent colour, without the desktop margin; `src-tauri/icons/` has exactly the files the bundle uses |
| `src/ui/start-view.test.ts` | The start-up errors' texts and choices in both languages, opening the guide of the chosen language |
| `src/ui/taxman/follow.test.ts` | When Maksuvalvonta shows a change of the store: at once, after an open form, when the page is opened again, or instead of a question |
| `src/ui/debts/rows.test.ts` | The texts of the Perintä page and of the start menu's count, the note beside "Vie tiedot", the closing question, the counts and the question in English, the selection after a case is closed |
| `src/menu.test.ts` | The start menu's groups, their headings and cards |
| `src/ui/references/rows.test.ts` | The order and texts of the Vakioviitteet page, the deletion question, where the focus goes |
| `src/domain/settings.test.ts` | Settings validation; the transfer file's settings, version 4, versions 1–3 getting the defaults they lack, refusing newer versions, files of the predecessor app, rejecting non-settings, no decisions in the file, the same file in both languages of the app |
| `src/routing.test.ts` | Hash → route, including `#/ohje/<id>` and `#/perinta/<id>` |
| `src/ui/help/render.test.ts` | GitHub-compatible heading slugs; link, image and blockquote rendering; the table of contents; `APP_VERSION` equals `package.json` |
| `src/docs.test.ts` | The documentation, see below |

### The database bridge

The database tests above run the app's own SQL in a real SQLite, through `node:sqlite` ([`services/db/node.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/db/node.ts), tests only). That is why Node.js 22.13 is the oldest version that works.

The Rust side has its tests in [`src-tauri/db/src/lib.rs`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src-tauri/db/src/lib.rs): a failing batch is undone, a missing file is not created, a second opener is refused, a damaged file is left alone, deleted values do not stay on the disk, and development has its own file. They need Rust but not Tauri's system libraries.

## Checking the desktop app

Some things can be seen only in the desktop app: the real database, the lock, the start-up errors, the save dialog, questions. The app finds its data by its identifier, so a careless start can open the treasurer's real data.

- **Never start a release build on a computer with real data.** It opens the real database, and on the first start it moves the old data.
- **Never check the app with its own identifier there,** not even as a development build: the web view's storage may be the same.

Use an isolated build instead:

1. Serve the working copy on a port of its own: `npx vite --port 5287 --strictPort`. Restart Vite after code changes if file watching is off.
2. Build with another identifier and another target folder:

   ```sh
   TAURI_CONFIG='{"identifier":"test.invalid.kv-isolated","build":{"devUrl":"http://localhost:5287"}}' \
     cargo build --manifest-path src-tauri/Cargo.toml --target-dir <temporary folder>
   ```

3. Copy the built program to another name, so that it cannot be mistaken for the real app.
4. Start the copy with `HOME` and `CFFIXED_USER_HOME` pointing to an empty folder.
5. Before you use the app, check in the web inspector that `localStorage` is empty. If it is not, close the app: the isolation does not work.

## The documentation test

[`src/docs.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/docs.test.ts) keeps the user guides in both languages (`docs/kayttoohje.md` and `docs/user-guide.md`) and this wiki in step with the app. The tests of a guide run over both of them.

- **`covers every user-facing message`:** both fragments of every pair in `MESSAGES` must appear, each in the guide of its own language, in the chapter "Viestit ja niiden korjaaminen" / "Messages and how to fix them". A mention elsewhere in the guide does not count. The exceptions are in `IN_THE_TOOL_CHAPTERS`. The list holds a stable fragment, in Finnish and in English, of every message the app shows (blocks, warnings, notices, field errors, error toasts). It does not discover new messages by itself; adding the fragment is part of adding a message ([Development](Development#user-facing-messages)).
- **`every message fragment is a text of the app`:** both fragments of a pair must be in the same text of `src/texts/fi/` and `src/texts/en/`, so a message that is reworded or removed is noticed. The values of a text are markers there, so a fragment may not contain one: shorten it, or make two pairs. Never change a text to fit the test.
- **The two guides match:** they have the same heading levels and the same pictures in the same order, no section is empty, and each guide links to the other one at the top. The first paragraph of each tool chapter in the English guide has the tool's Finnish name. The tests do not compare the meaning, so change both guides together.
- **The names of an English report:** the table in "Englanninkieliset tiedostot" and "Files in English" has every column and row type name of `DEFAULT_BOOKKEEPING` with its name in `ENGLISH_BOOKKEEPING`, and Maksuvalvonta's two columns.
- **The guide's structure:** it opens with "Miksi tämä sovellus on olemassa?" / "Why does this app exist?" and the "Käytä omalla harkinnalla" / "Use your own judgement" notice (a blockquote that links to the Issues page and the licence).
- **The guide's links and images:** every `(#id)` link matches a heading slug, every image is an existing `../public/ohje/*.png` (in the English guide `../public/ohje/en/*.png`), every web link is one that the desktop app may open, and every "Ohje" / "Guide" link of the app points to an existing section of the guide in its language (the slugs of the tools' names, such as `perintä` and `collection`; a heading slug keeps its ä). `guideUrl()`, which the start-up error page opens, points to the section on a damaged or missing database in the guide of the language.
- **The database in the guide:** "Tietosuoja" / "Privacy" names the folder on every system and says that the database and its copy contain names.
- **The names:** the guides, `index.html`, the app's sources (except comments in `src/domain/bookkeeping/`) and the wiki use the present names. A guide may use the old app name only in its update section, and the wiki only as "MobilePay Helper 1.2.0".
- **Updating from MobilePay Helper 1.2.0:** the values installed copies depend on ([Build and release](Build-and-Release#values-that-must-not-change)) the warning about deleting the data, which both guides and the release notes must give before they tell the user to remove the old app, and the separate tag name of a manual test build.
- **The release notes:** they end with the section `In English`, which has every file type of the Finnish download table, the first launch and links to the English guide and its section "Files in English".
- **The wiki:**
  - exactly the planned pages exist, and `Home.md` starts with the overwrite warning;
  - every `Page.md` / `Page.md#anchor` / `#anchor` link resolves to a page and a heading slug, and every `images/…` file exists;
  - every link to `https://github.com/jerealeksanteri/kirstunvartija/blob/main/<path>` (or `tree/main`) names a file or folder that exists, so source links do not rot silently;
  - the sidebar lists every page;
  - on every page except the Glossary and the sidebar, the first mention of each [Glossary](Glossary) term (outside headings and code) is a link to that term.
- **No real-looking data** in the guides or the wiki: every isolated run of 5–6 digits must be 12345, 23456 or 34567, and the only IBAN is the test IBAN `FI21 1234 5600 0007 85`. Write amounts with a decimal comma and dates with dots so they never look like a sales point number.

## The wiki link rewrite

[`scripts/wiki-links.test.sh`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/scripts/wiki-links.test.sh) checks [`scripts/wiki-links.sh`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/scripts/wiki-links.sh), which turns `Page.md` and `Page.md#anchor` links into wiki links and leaves absolute, `mailto:`, `images/` and in-page links alone. Run it with `bash scripts/wiki-links.test.sh`. The wiki workflow runs it before every publish.

## Fixtures

[`src/domain/bookkeeping/fixtures.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/fixtures.ts) builds files as bytes, with invented data only:

- `opCsv(rows, { eol, encoding, trailingEol })`: an OP statement with the ten columns, `;`-separated, optionally CRLF, Windows-1252 or without a final newline.
- `mpCsv(rows, { bom, newestFirst, quoteAll, omit, english })`: a MobilePay report with the 21 columns, `,`-separated, RFC 4180 quoting where needed; options for a BOM, reversed order, quoting every field and leaving columns out (for example `Viesti`), and writing the header and row types in English. `ENGLISH_BOOKKEEPING` has the settings that read such a report.
- `ledger(salesPoint, days, { name, payoutEvery })`: a consistent ledger: each day's sales, refunds and extra rows, one fee row per day (30 cents per sale), and a payout after every `payoutEvery` days when the balance is positive (otherwise after the next day that ends positive). Every row has a correct `Saldo`. The customer is always "Testi Asiakas".
- `mobilePayRef(salesPoint, isoDate)`: the default reference in its report form and its grouped bank form (with a fixed check digit, since nothing validates it).

[`src/domain/taxman/fixtures.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/fixtures.ts) adds Maksuvalvonta's builders:

- `formsXlsx(header, rows, { inlineStrings, richText, numbers, emptyTrailingRows, sheetPath })`: a Forms-like XLSX built with fflate's `zipSync` (shared or inline strings, rich text with a phonetic run, numeric cells, a sheet at another path);
- `formsCsv(header, rows, { encoding, delimiter })`: the same as CSV, UTF-8 or Windows-1252;
- `taxOpCsv(rows)`: an OP statement like `opCsv`, but the caller sets the archive id;
- `registrant`, `payment` and `taxEvent`: domain objects with sensible defaults (event 1834 "Pikkujoulut", 15,00 €);
- `base(over)`: the input of a whole run, two events with their payment files and registrations.

MobilePay reports for Maksuvalvonta are built with `mpCsv`, which already takes a customer name and a PSP reference.

Use only the sales points 12345, 23456 and 34567 in tests and fixtures.

## Help fixtures and the guide's screenshots

The screenshots in [`public/ohje/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/public/ohje) (Finnish) and [`public/ohje/en/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/public/ohje/en) (English, with the same names) are made from invented files, so they can be retaken whenever the UI changes.

`npm run help:fixtures -- [--lang en] [out-dir]` runs [`scripts/help-fixtures.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/scripts/help-fixtures.ts) with `tsx` and writes these files to `out-dir` (default `./help-fixtures/`, or `./help-fixtures/en/` with `--lang en`; both are git-ignored, never commit them):

- `tiliote.csv`: a December 2026 statement with the payouts of three sales points (12345 Tapahtumat and 23456 Kioski weekly, 34567 Jäsenmaksut every two weeks) and a few ordinary rows;
- `mobilepay-raportti.csv`: one combined report starting eight days before December, so December's first settlements are complete;
- `mobilepay-raportti-kesken.csv`: the same, but sales point 12345 starts on 4 December, so its first December settlement is incomplete and the download is blocked;
- for Maksuvalvonta, two invented events, 1834 "Pikkujoulut" (15,00 € / 20,00 €) and 1847 "Sitsit" (12,00 €): `taxman-mobilepay.csv` (the event payments of 12345 Tapahtumat), `taxman-tiliote.csv` (two transfers), `ilmoittautumiset-pikkujoulut.xlsx` and `ilmoittautumiset-sitsit.xlsx` (Forms-like exports), and `kirstunvartija-tiedot-esimerkkiyhdistys-ry.json` (a transfer file with the settings, the vakioviitteet, the events and the links, see below). It also has an event that is not due yet, two checked ones, one of them the previous year's Pikkujoulut on the same vakioviite, and a link without a vakioviite.

With `--lang en` the files have the same names, amounts, dates and people. The sales points are Events, Kiosk and Membership fees, the events Christmas party, Sitsit dinner, Spring trip and Autumn cruise, and the Forms headers and answers are in English. The MobilePay reports have the English names of `ENGLISH_BOOKKEEPING`, and the transfer file has them in the settings, with `Customer name` and `PSP reference` for Maksuvalvonta. The bank statements are the same Finnish ones. The English names of the report's other columns are invented: they are not in MobilePay's documentation.

The script is not covered by `npm run typecheck` (`tsconfig.json` includes only `src`); `tsx` strips its types without checking them.

To retake the screenshots, once in each language when both change:

1. Run `npm run help:fixtures` (for the English ones `npm run help:fixtures -- --lang en`) and `npm run dev`.
2. Open the app in a new tab (the preview starts empty). Choose the language with the switch in the top bar first, because changing it forgets the dropped files. The steps below use the Finnish names; in English the pages, buttons and events are the same ones. On the first-launch page select **Tuo tiedot**, choose `kirstunvartija-tiedot-esimerkkiyhdistys-ry.json` and save. Choose the light theme. The script dates the events relative to the day it runs, so run it on the same day.
3. Hide the preview notice, which the desktop app does not have, in the page only: `document.getElementById('preview-notice').style.display = 'none'`.
4. Use a 1280 px wide viewport and take the screenshots the guide uses:
   - `aloitusvalikko.png` (start menu, taken last so that Perintä shows its count), `asetukset.png` (settings) and `vakioviitteet.png` (the vakioviitteet and their events);
   - `link-generator.png`: Tapahtumat, the target Pikkujoulut of this year, 15 €;
   - `kirjanpito-tiedostot.png` (after dropping `tiliote.csv` and `mobilepay-raportti.csv`), `kirjanpito-yhteenveto.png` (summary), `kirjanpito-myyntipaikka.png` (a sales point card), and `kirjanpito-estetty.png` (with `mobilepay-raportti-kesken.csv` instead);
   - for Maksuvalvonta, select Pikkujoulut and Sitsit, drop `taxman-mobilepay.csv` and `taxman-tiliote.csv`, and drop each event's XLSX on its own target. Give the Pikkujoulut column "Maksaja, jos eri" the role "Maksajan nimi". Take `taxman-valinta.png` (the event list and the download range) and `taxman-mappays.png` (the Pikkujoulut mapping with the suggested prices, their "ehdotus" badges, "Vahvista summat" and the preview, before confirming). Then select **Vahvista summat** for Pikkujoulut (a two-price event is not checked before that) and move Pekka Virtanen of Pikkujoulut and Aino Esimerkki of Sitsit to Perintä (**Siirrä perintään**; answer OK to the question about open suggestions);
   - `perinta.png`: in Perintä, record a reminder and a collection contact for Pekka Virtanen and give him a note, and leave Aino Esimerkki without contacts;
   - `taxman-tulokset.png` (the Pikkujoulut result card): go back with **Takaisin Maksuvalvontaan**, so that one row shows its case and the others the transfer button.

   In English some texts take more lines: take `aloitusvalikko.png`, `kirjanpito-yhteenveto.png` and `kirjanpito-estetty.png` with a slightly higher viewport, so that they show the same things as the Finnish ones.
5. Keep each PNG at most 1280 px wide and ideally under 200 KB. Crop by sizing the viewport to the area you want: `sips -c` crops around the centre and ignores `--cropOffset`. `sips -Z 1280 <file>` scales down.
6. Look at every image before committing: the tests check the Markdown for real-looking numbers, not the pixels.

**Playwright caveat.** If you drive the browser with the Playwright MCP server, it writes files only inside its allowed roots, which need not include your working copy or worktree; screenshots then land in a `.playwright-mcp/` folder elsewhere. Save them there and copy them into `public/ohje/` or `public/ohje/en/`. Any installed Chrome works too: start it headless with `--remote-debugging-port` and a temporary `--user-data-dir`, and use `Page.captureScreenshot` with a `clip`. Alternatively, `browser_run_code_unsafe` with `page.screenshot({ path, clip })` writes to an absolute path (for example a scratch folder outside the repository) and can clip one card or panel of a long page. `.playwright-mcp/` is git-ignored; do not commit it, and delete stray copies afterwards.
