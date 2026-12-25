# Architecture

Kirstunvartija is a single-page TypeScript app built with Vite. The app people use is the build inside a Tauri 2 desktop shell. The same build also opens in a browser, but only as a preview for development. There is no server and no network traffic: the data lives in a local SQLite database, and dropped files live in memory.

## Directory structure

```
index.html                  All static markup: top bar, the eight <main> views and the start-up error view, the dialogs, the icon sprite
package.json                Version (single source), scripts, exact-pinned marked, fflate and tsx
vite.config.ts              Relative base './', dev port 5173, Vitest config (node environment)
LICENSE                     MIT
docs/
  kayttoohje.md             User guide in Finnish
  user-guide.md             User guide in English; both are bundled into the app, which shows the one in the chosen language at #/ohje
  wiki/                     This wiki (published to the GitHub wiki)
  superpowers/specs/        Design specs (Finnish); plans/ holds the implementation plans
public/ohje/                Screenshots of the Finnish guide, and of the English one in en/ (invented data only)
scripts/help-fixtures.ts    Writes invented files for the guide's screenshots
src/
  main.ts                   Entry point: chooses the language, opens the data, shows the app or the start-up error
  app.ts                    runApp: views, routing, wiring of Maksulinkit
  routing.ts                Hash → route
  config.ts                 APP_NAME, MobilePay link base, storage keys, APP_VERSION
  texts/                    The user-visible texts in two languages (see Texts below)
    index.ts                Language, the live bindings `texts` and `language`, setLanguage
    fi/, en/                One file per area (common), joined by index.ts
    render.ts               For tests only: every text of a language as plain strings
  docs.test.ts, menu.test.ts  Keep the guide and the wiki honest, and the start menu grouped (see Testing)
  domain/                   Pure logic, no DOM; everything is unit-tested
    amount.ts, reference.ts, iban.ts, payment.ts, template.ts, instructions.ts, format.ts, accents.ts
    data.ts                 AppData: everything the app keeps between runs
    catalogue.ts            Vakioviitteet, events and links: the rules for changing them
    debts.ts                Perintä's cases: contacts, amount, closing, the page's groups
    links.ts                What a link is for, saving a link, the rows of the saved list
    settings.ts             Settings model, validation, the transfer file's settings and export
    transfer.ts             The transfer file's vakioviitteet, events and links: checking and merging
    legacy/                 The one-time move from localStorage: saved-link.ts, group.ts, migrate.ts
    bookkeeping/            Kirjanpito logic
      csv.ts                Bytes → records with byte ranges (RFC 4180, UTF-8 / Windows-1252)
      values.ts             Amounts as integer cents, dates as ISO strings
      settings.ts           Bookkeeping settings, defaults, validation, reference helpers
      statement.ts          OP statement parsing and MobilePay row recognition
      report.ts             MobilePay report parsing
      settlements.ts        Saldo chain, joining files, settlement periods
      reconcile.ts          Matching to the statement, totals, reference split, voucher lines
      clean.ts              The cleaned statement's bytes
      attachment.ts         The voucher attachment's bytes
      index.ts              runBookkeeping: the orchestrator and the download gate
      fixtures.ts           Test data builders (invented data only)
    taxman/                 Maksuvalvonta logic (see Payment-Tracking)
      events.ts             Events with their prices, selectability, download range, sales points
      own-event.ts          Which event of a vakioviite a payment belongs to, and when that is certain
      lifecycle.ts          Checking an event and opening it again: status, decisions, used payments
      payments.ts, hash.ts  OP and MobilePay files → payments, ids, de-duplication
      xlsx.ts               A small XLSX reader on fflate
      registrations.ts      Forms table + mapping → registrants
      mapping.ts            Role and price suggestions, templates
      names.ts, references.ts  Name word sets and tiers; references in free text
      match.ts              Decisions, used payments, the matching steps, amounts, totals
      messages.ts           Reminder and collection texts, BCC line, tab-separated list
      debts.ts              Which registrant has which collection case, who can be moved to Perintä
      store.ts              Decisions and mappings by event id, pure
      settings.ts           Maksuvalvonta settings, defaults, parsing, validation
      index.ts              runTaxman: the orchestrator
      fixtures.ts           Forms XLSX/CSV and OP builders (invented data only)
  services/                 Browser and desktop APIs behind small wrappers
    startup.ts              Opens the database, moves the old data, tells why it could not start
    store.ts, queue.ts      The data in memory and the queue that writes its changes
    preview.ts              The browser's stand-in for the database
    db/                     schema.ts (migrations), read.ts, write.ts, tauri.ts (the bridge), node.ts (tests only)
    legacy.ts               The old localStorage keys and the marker of a finished database
    storage.ts              localStorage: the light/dark mode
    language.ts             localStorage: which language to start in, and storing the choice
    platform.ts             Browser vs desktop: saving files, opening links
    reason.ts, clipboard.ts, qr.ts, files.ts
  ui/                       One module per part of the page
    bookkeeping/            view.ts (intake, summary, download), results.ts, cards.ts
    taxman/                 view.ts (events, range, intake), mapping.ts, results.ts (cards, decisions), copy.ts, follow.ts
    debts/                  Perintä: view.ts, rows.ts (texts)
    references/             Vakioviitteet: view.ts, rows.ts (texts and order), dialog.ts
    help/                   render.ts (Markdown → HTML, heading slugs), view.ts
    page-texts.ts           Fills index.html with the texts it names
    language-switch.ts      The language switch: the question, waiting for the saving, loading the page again
    unsaved.ts              Whether a form differs from its state when it was opened or saved
    reading.ts              Which batches of files are still being read; used by Kirjanpito and Maksuvalvonta
    start-view.ts           The start-up error and its choices
    save-notice.ts          "Muutoksia ei voitu tallentaa", until the changes are written
    confirm.ts              askConfirm, the only way to ask a question, with an optional tick box
    inline.ts               openInline: swaps a row's buttons for a small form; used by Maksuvalvonta and Perintä
    event-dialog.ts         Adding and editing an event; used by Vakioviitteet and Maksulinkit
    settings-view.ts, payment-form.ts, summary.ts, instructions.ts, saved-list.ts, appearance.ts, app-icon.ts, toast.ts, dom.ts
  styles/                   tokens.css (all colours), base, layout, components, print
src-tauri/                  Desktop shell: tauri.conf.json, capabilities/default.json, src/lib.rs, app-icon.svg, icons
  db/                       The crate kirstunvartija-db: opens the SQLite file and runs statements
.github/workflows/          ci.yml (every push and PR) and release.yml (desktop builds on version tags)
```

## Texts

`src/texts/index.ts` exports `texts`, the texts of the chosen language, and `language`. Both are live bindings: `setLanguage` reassigns them, and every module that imported them sees the new value. A value copied from them at module level would keep the old language, so a text is read inside a function, when it is used. The language is Finnish until `main.ts` calls `setLanguage`, before anything else ([Startup](#startup)). The English areas are typed as `Texts[…]`, so the type check fails on a missing or extra text; see [User-facing messages](Development#user-facing-messages) for the rules.

`index.html` has no texts of its own: an element names one in `data-t` (its text) or `data-t-aria-label`, `data-t-title`, `data-t-placeholder` or `data-t-href`, as a path under `texts.page`. `fillPage()` in [`src/ui/page-texts.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/page-texts.ts) puts them in and sets `<html lang>`, as soon as `main.ts` has set the language; `page-texts.test.ts` fails on a text written in the page.

## Domain and UI are separate

Everything that decides something lives in [`src/domain/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/src/domain). These modules are pure functions: no DOM, no storage, no clock, no randomness except new ids in `settings.ts` (elsewhere a new id is a parameter). They take bytes or plain values and return plain objects, so every rule can be tested with Vitest in a node environment.

[`src/ui/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/src/ui) only renders those objects and wires events. The UI never computes a sum or a status itself. One deliberate exception: the UI decides which strings are hidden in print (`.bk-private`), because that is presentation.

User-facing text is in Finnish and English in `src/texts/` ([Texts](#texts)); the domain modules still decide which message applies, and return it ready. Every user-facing message is also explained in the user guide of both languages, and [`src/docs.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/docs.test.ts) checks that (see [Development](Development)).

## Data flow in Kirjanpito

```mermaid
flowchart LR
  files["Dropped files (bytes)"] --> csv["readCsv"]
  csv --> kind{"detectKind"}
  kind -->|statement| st["parseStatement"]
  kind -->|report| rp["parseReport"]
  kind -->|unknown| err["FileStatus with error"]
  rp --> led["buildLedgers"]
  st --> rec["reconcile"]
  led --> rec
  rec --> gate{"download gate"}
  gate -->|open| clean["cleanStatement"]
  gate -->|open| att["buildAttachment per sales point"]
  gate --> res["BookkeepingResult"]
  clean --> res
  att --> res
```

1. [`ui/bookkeeping/view.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/bookkeeping/view.ts) reads each dropped or picked file into a `Uint8Array` and keeps a list of entries (name, bytes, detected kind). The same file name again replaces the old entry. A second statement replaces the first only after a question ([`askConfirm`](#questions-to-the-user)).
2. On every add or remove, the view calls `runBookkeeping(entries, settings.bookkeeping, settings.salesPoints)` in [`domain/bookkeeping/index.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/index.ts) and re-renders everything from the result. Nothing is cached between runs.
3. `runBookkeeping` reads every file with `readCsv`, detects its kind from the header ([Recognition rules](Recognition-Rules#file-kind)), parses the first statement and every report, and records a `FileStatus` per file. A file that throws becomes `Tiedostoa ei voitu lukea CSV-tiedostona.`
4. Without a usable statement it returns `result: null` and the notice `Lisää OP:n tiliote.` Without reports it still reconciles (every MobilePay row is then "missing") and adds the notice `Lisää MobilePayn raportit.`
5. Otherwise `bookkeep()` builds the ledgers, reconciles, evaluates the [download gate](Download-Gate), and only when the gate is open produces the cleaned statement and the attachments.

The return type is:

```ts
interface BookkeepingRun {
  files: FileStatus[];               // one per input file: kind, ok, rows, date range, sales points, error, note on unknown row types
  result: BookkeepingResult | null;  // null without a usable statement
  notice: string | null;             // 'Lisää OP:n tiliote.' / 'Lisää MobilePayn raportit.'
}
```

`BookkeepingResult` extends the `Reconciliation` from [`reconcile.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/reconcile.ts) (matches, current and previous-year totals, settlements not on the statement, unpaid rows, suspects, ledger errors, counts, notices, rows needing action) with the statement summary, the duplicate count, `cleaned` and `attachments` (both `null` while the gate is closed), the `gate`, `removedCents` and `voucherNetCents`. A future export to [Kitsas](Glossary#kitsas) would start from the same object: `voucher` on each sales point's totals already holds the lines.

### Memory only

File contents and results exist only in the view's closure. [`app.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/app.ts) calls `bookkeepingView.close()`, which drops them, on every route change except to Kirjanpito itself and to the user guide (so the user can read the guide mid-task and come back). The "Tyhjennä" button drops them too. A generation counter makes a file read that finishes after a reset be ignored.

The report's customer name and phone columns are never read into `ReportRow`; they exist only as raw bytes, which the voucher attachment copies.

## Maksuvalvonta

Maksuvalvonta follows the same pattern: [`ui/taxman/view.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/taxman/view.ts) keeps the dropped files, the registration tables and the selected events in its closure and calls `runTaxman` in [`domain/taxman/index.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/index.ts) on every change. `app.ts` calls `taxmanView.close()` on every route change except to Maksuvalvonta, to Perintä and to the guide, because the treasurer looks at the cases in the middle of a check. The start menu does forget the files, so Perintä has a direct link back, "Takaisin Maksuvalvontaan", when `hasFiles()` is true. "Tyhjennä" drops the files but keeps the selection.

The view draws itself again on every change of the store. A change made elsewhere, such as the undo of a deleted link, would close a note that is being typed, so it waits until the form is closed; [`follow.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/taxman/follow.ts) decides that. While the page is hidden behind Perintä or the guide, every change waits, and the page is drawn when it is opened again. While a change is waiting the results are older than the data, so a button that asks for a confirmation draws the page again instead of asking.

Unlike Kirjanpito, Maksuvalvonta persists something: the manual decisions (which contain registrants' e-mails or names) and the per-event column mappings. They are in the database under the event's id; the decisions are deleted when the event is marked checked. After that only the ids of some payments stay, without names, and the [collection cases](#perintä) of those the treasurer moved to Perintä. None of this goes into the transfer file. It also reads the report's customer name, from its own column setting, into its own payment model; Kirjanpito's `ReportRow` stays without it. The data flow, the matching rules and the storage lifecycle are on [Payment tracking](Payment-Tracking).

## Perintä

Perintä (`#/perinta`) is the treasurer's list of the people whose payment is still expected. In the code a [perintätapaus](Glossary#perintätapaus) is a `Debt`; the Finnish word is only in texts and in the route. The rules are in [`domain/debts.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/debts.ts) and the page in [`ui/debts/view.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/debts/view.ts). It needs no files: everything it shows comes from the store, and it is drawn again on every change. A form that is open in another row is moved to the new row as the same element, so typed text stays. The selection, the chosen messages and the opened contact lists live in the view and are dropped when the page is left.

A case gets into the data only through a transfer button on a Maksuvalvonta result card. How that works, and how a case finds its registrant again, is on [Payment tracking](Payment-Tracking#collection-cases).

## Data and storage

`AppData` in [`domain/data.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/data.ts) is everything the app keeps: the settings, the catalogue (vakioviitteet, events, links), Maksuvalvonta's decisions and mappings, the used payments, and Perintä's cases with their contacts (`debts`). The whole of it is in memory while the app runs, so the views read it synchronously.

```mermaid
flowchart LR
  ui["Views"] -->|"update(change)"| store["createStore: AppData in memory"]
  store -->|"diffStatements(prev, next)"| queue["createQueue"]
  queue -->|"one batch"| bridge["db_batch (Rust)"]
  bridge --> file["kirstunvartija.db"]
  store -->|"onChange"| ui
```

- **The store** ([`store.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/store.ts)): `update(change)` takes a pure function from the old data to the new. Memory changes at once; the difference becomes SQL statements that are queued as **one batch**. So whatever has to change together (a checked event, its removed decisions and its used payments) is done in one `update`.
- **The queue** ([`queue.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/queue.ts)) writes in order. A failed batch stays first and stops everything behind it, until the next change or "Yritä uudelleen" on the notice `Muutoksia ei voitu tallentaa. …`. A batch may therefore run twice, and every statement in [`write.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/db/write.ts) is safe to repeat.
- **Reading** ([`read.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/db/read.ts)) happens once, at start. A row that cannot be read is an error, not a row that is left out: otherwise the next save could delete it.

### The database bridge

The SQL is in TypeScript; Rust only runs it. [`src-tauri/src/lib.rs`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src-tauri/src/lib.rs) has three commands: `db_open(create)`, `db_select(sql, params)` and `db_batch(statements)`. The work is in the crate [`src-tauri/db/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/src-tauri/db), which does not depend on Tauri, so its tests run without a desktop:

- The file is `kirstunvartija.db` in `app_local_data_dir()`. Development builds use `kirstunvartija-dev.db` in the same folder.
- Opening takes an exclusive lock (`locking_mode=EXCLUSIVE`) for as long as the app runs. A second window gets `locked`. This is also why a backup can be put back only while the app is closed.
- `secure_delete` is on and the journal is emptied, so deleted names do not stay on the disk.
- Without `create` a missing file is reported as `missing` and is not created. A file that cannot be reached is `failed`, never `missing`.
- `db_select` refuses to write, and `db_batch` is one transaction.

### The schema

`MIGRATIONS` in [`schema.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/db/schema.ts) has one entry per schema version, and SQLite's `user_version` tells how many of them a file has. Each missing entry runs in its own transaction together with its version number. **A released entry is never edited; a change to the schema is a new entry.** The tables are `meta`, `settings` (one JSON row), `standard_refs`, `events`, `links`, `decisions`, `mappings` and `used_payments`, and from version 2 on `debts` and `debt_contacts`. The rows under an event are deleted with it, and a case's contacts with the case (`ON DELETE CASCADE`).

| Version | Released in | What it added |
|---|---|---|
| 1 | 2.0.0 | The first eight tables |
| 2 | 2.1.0 | `debts` (one case per event and registrant id, `amount_cents` above 0) and `debt_contacts` (`type` is `reminder`, `collection` or `other`). Existing rows are not touched |

A version 2 database does not open in 2.0.0, which shows the `newer` failure below.

### Startup

[`main.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/main.ts) does three things in this order, because each needs the one before it:

1. **The language** is set: `startLanguage` in [`services/language.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/language.ts) takes the choice stored in `mph-lang`. Without one it infers the language and stores it at once: Finnish when any other `mph-…` key shows that the app has been used on this computer, otherwise Finnish for a Finnish system and English for any other. Storing it must come before the database is opened: the first start leaves the marker `mph-database-v1`, which the second start would take for an earlier use, and the language would change. Without a working `localStorage` the system's language is used.
2. **The page** gets its texts (`fillPage`), and the start-up error page and the switches in the top bar are made. So the language can be changed also when the data cannot be opened.
3. **The data** is opened, as below, and the app is started.

Changing the language loads the page again (`changeLanguage` in [`ui/language-switch.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/language-switch.ts)), so nothing on the page has to be redrawn in place. It first asks when files or something typed would be lost, then waits for the data to be opened and the queue to be written, stores the choice and reloads. After a failed write it refuses, because the change is only in memory. A new form that keeps typed data must be added to `unsaved` in `app.ts`, or changing the language loses the data without a question. Dialogs need nothing, because the top bar cannot be used while one is open.

`start` in [`startup.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/startup.ts) opens the data before any view is drawn. The guiding rule: data that is missing or cannot be read is a failure, never a first launch.

1. The `localStorage` key `mph-database-v1` is a marker that this computer has had a finished database. With the marker, the file is opened without creating it, and a missing, empty or unfinished one gives `missing`.
2. A file with a newer schema gives `newer` and is not changed.
3. In a database that is not finished, the old `localStorage` data is moved (`migrateLegacy`), or an empty start is written when there is none. The rows go in as one batch with `migration = pending`, are read back and compared, and only then is `migration = done` written. An error here gives `migration`; the old data is untouched and the next start begins again.
4. After a finished move the marker is written first and the old decisions (`mph-taxman-v1`) are removed after it. In the other order, a stop in between and a lost file would look like a first launch. The old settings and links stay where they were, as a copy that is never updated.

The report of the move is in `meta` and is given at every start until the user selects "Selvä". A failure is shown by [`start-view.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/start-view.ts) with the path, the reason and its choices. "Yritä uudelleen" is always there. With `missing` there are also "Palauta vanhat asetukset ja linkit" (`restore`, when old settings or links exist) and "Aloita alusta" (`fresh`). Neither choice changes a finished database. "Avaa käyttöohje selaimessa" is there too, also after a crash: it opens `guideUrl()` ([`config.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/config.ts)), the guide of the chosen language, in the browser, because the app's own guide cannot be shown before the data is open. It is not a start choice, so it works while the others are disabled.

### The browser

In a browser there is no database. [`preview.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/preview.ts) keeps `AppData` in `sessionStorage` until the tab is closed, and the page says `Esikatselu – tietoja ei tallenneta.` The old `localStorage` data is not read or changed there.

## Questions to the user

**Never use the browser's `confirm`, `alert` or `prompt`.** In the desktop app `tauri-plugin-dialog` replaces them with functions that return a promise. A promise is always truthy, so `if (!confirm(…)) return;` never stopped anything there, and deletions went through without an answer. In a browser the same code worked, which is why nobody noticed.

`askConfirm` in [`ui/confirm.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/confirm.ts) is the only way to ask. It shows a dialog of the page, with "OK" and "Peruuta", and resolves to a real boolean; Escape or moving to another view means no. An optional second argument, a `Tick` with a `label`, a `hint` and a `value`, adds a tick box between the question and the buttons. `value` is its initial state and, once the question is closed, the treasurer's choice. It counts only when the answer was yes. [`confirm.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/confirm.test.ts) searches every source file and fails if one uses a native dialog.

## Routing

[`routing.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/routing.ts) maps the URL hash to a route; [`app.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/app.ts) shows exactly one `<main>` per route.

| Hash | View | `<main>` id |
|---|---|---|
| `#/` (and anything unknown) | Start menu | `menu-view` |
| `#/linkit` | Maksulinkit | `main` |
| `#/viitteet` | Vakioviitteet | `references-view` |
| `#/kirjanpito` | Kirjanpito | `bookkeeping-view` |
| `#/maksuvalvonta` | Maksuvalvonta | `taxman-view` |
| `#/perinta` | Perintä | `debts-view` |
| `#/perinta/<case-id>` | Perintä, with focus on that case; an unknown id opens the page as usual | `debts-view` |
| `#/asetukset` | Settings | `settings-view` |
| `#/asetukset/pohja` | Settings, with the instruction template opened | `settings-view` |
| `#/ohje` | User guide | `help-view` |
| `#/ohje/<heading-slug>` | User guide, scrolled to that heading | `help-view` |

Without stored settings (first launch: the database has no settings row), every route shows the settings view in setup mode, and the top bar hides the Settings and guide links. Saving the settings goes to `#/`. When the data could not be opened, no route is shown at all, only `start-view`. Stored settings that cannot be read or no longer validate are such a failure too ([Settings](Settings#reading-stored-or-imported-values)).

The user guide has two files, [`docs/kayttoohje.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/kayttoohje.md) in Finnish and [`docs/user-guide.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/user-guide.md) in English. [`ui/help/guides.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/help/guides.ts) imports both with Vite's `?raw` and gives the one in the chosen language. The routes are the same in both languages, but a heading slug belongs to one of the guides: the "Ohje" links of the views read theirs from the texts (`guideHref`), and an unknown slug opens the guide from the beginning. The guide is rendered by [`ui/help/render.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/help/render.ts) with `marked` (pinned exactly). `headingSlug` follows GitHub's anchor rule, so `[x](#heading)` works on GitHub and becomes `#/ohje/heading` in the app; `../public/ohje/x.png` becomes `ohje/x.png`, and the English `../public/ohje/en/x.png` becomes `ohje/en/x.png`; a blockquote becomes a notice box; external links open in the system browser.

## Tauri shell and platform differences

The desktop app is the web build inside a Tauri 2 window ([`src-tauri/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/src-tauri)).

- [`tauri.conf.json`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src-tauri/tauri.conf.json): the version is read from `../package.json`; the window has `dragDropEnabled: false`, because otherwise Tauri swallows file drops and the drop zone never sees them; a strict CSP allows only the app's own scripts and styles.
- [`capabilities/default.json`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src-tauri/capabilities/default.json): printing, the save dialog, writing the chosen file, and opening URLs only under `https://mobilepay.fi/*` and `https://github.com/jerealeksanteri/kirstunvartija/*`. A new external link in the guide needs its URL added here, or it will not open on the desktop.
- [`src/lib.rs`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src-tauri/src/lib.rs): registers the dialog, fs and opener plugins, the three [database commands](#the-database-bridge), and the log plugin in debug builds only. The app's own commands need no capability.

Besides [where the data is](#the-browser), all differences between browser and desktop are in [`services/platform.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/platform.ts):

| Function | Browser | Desktop |
|---|---|---|
| `isDesktop` | `false` | `true` when `window.__TAURI_INTERNALS__` exists |
| `saveFile(data, { fileName, filter })` | Blob + `<a download>`; always resolves `true` | Native save dialog, then `writeFile` / `writeTextFile`; resolves `false` when cancelled |
| `openExternal(url)` | `window.open(url, '_blank', 'noopener')` | Opener plugin (system browser), limited by the capability allow-list |

**Printing** is plain `window.print()`, called only by **Tulosta** in Kirjanpito. On Windows and Linux it is the webview's own. On macOS Tauri replaces it with its command `plugin:webview|print`, which needs `core:webview:allow-print` in the capabilities; without it the button does nothing and shows no error. That command also sets the paper margins to 0, so `print.css` gives them with `@page`.

The Tauri modules are imported lazily inside these functions, so the web build never loads them. In the desktop webview `<a download>` and `target="_blank"` do nothing, which is why every download and external link must go through this module.

`main.ts` also cancels `dragover`/`drop` for files outside the drop zone, so a stray drop does not make the webview navigate to the file.
