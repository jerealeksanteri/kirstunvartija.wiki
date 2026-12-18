# Architecture

MobilePay Helper is a single-page TypeScript app built with Vite. The same build runs in a browser and inside a Tauri 2 desktop shell. There is no server and no network traffic: settings live in `localStorage`, and dropped files live in memory.

## Directory structure

```
index.html                  All static markup: top bar, the six <main> views, the icon sprite
package.json                Version (single source), scripts, exact-pinned marked, fflate and tsx
vite.config.ts              Relative base './', dev port 5173, Vitest config (node environment)
LICENSE                     MIT
docs/
  kayttoohje.md             Finnish user guide; bundled into the app and shown at #/ohje
  wiki/                     This wiki (published to the GitHub wiki)
  superpowers/specs/        Design specs (Finnish); plans/ holds the implementation plans
public/ohje/                Screenshots used by the guide (invented data only)
scripts/help-fixtures.ts    Writes invented files for the guide's screenshots
src/
  main.ts                   Entry point: state, routing, wiring of the Link Generator
  routing.ts                Hash → route
  config.ts                 APP_NAME, MobilePay link base, storage keys, APP_VERSION
  docs.test.ts              Keeps the guide and the wiki honest (see Testing)
  domain/                   Pure logic, no DOM; everything is unit-tested
    amount.ts, reference.ts, iban.ts, payment.ts, template.ts, instructions.ts, format.ts, accents.ts
    saved-link.ts           Saved links: id, start date, status, migration
    settings.ts             Settings model, validation, settings file (import/export)
    bookkeeping/            Bookkeeper's Helper logic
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
    taxman/                 The Taxman logic (see Payment-Tracking)
      events.ts             Saved links → events, selectability, download range
      payments.ts, hash.ts  OP and MobilePay files → payments, ids, de-duplication
      xlsx.ts               A small XLSX reader on fflate
      registrations.ts      Forms table + mapping → registrants
      mapping.ts            Role and price suggestions, templates
      names.ts, references.ts  Name word sets and tiers; references in free text
      match.ts              Decisions, stage 1, cross-assignment, stage 2, amounts, totals
      messages.ts           Reminder and collection texts, BCC line, tab-separated list
      store.ts              The stored state (decisions, mappings), pure
      settings.ts           The Taxman settings, defaults, parsing, validation
      index.ts              runTaxman: the orchestrator
      fixtures.ts           Forms XLSX/CSV and OP builders (invented data only)
  services/                 Browser and desktop APIs behind small wrappers
    platform.ts             Browser vs desktop: saving files, opening links
    storage.ts              localStorage: settings, saved links, light/dark mode, The Taxman's state
    clipboard.ts, qr.ts, files.ts
  ui/                       One module per part of the page
    bookkeeping/            view.ts (intake, summary, download), results.ts, cards.ts
    taxman/                 view.ts (events, range, intake), mapping.ts, results.ts (cards, decisions), copy.ts
    help/                   render.ts (Markdown → HTML, heading slugs), view.ts
    settings-view.ts, payment-form.ts, summary.ts, instructions.ts, saved-list.ts, appearance.ts, toast.ts, dom.ts
  styles/                   tokens.css (all colours), base, layout, components, print
src-tauri/                  Desktop shell: tauri.conf.json, capabilities/default.json, src/lib.rs, icons
.github/workflows/          ci.yml (every push and PR) and release.yml (desktop builds on version tags)
```

## Domain and UI are separate

Everything that decides something lives in [`src/domain/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/src/domain). These modules are pure functions: no DOM, no storage, no clock, no randomness except new ids in `settings.ts`. They take bytes or plain values and return plain objects, so every rule can be tested with Vitest in a node environment.

[`src/ui/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/src/ui) only renders those objects and wires events. The UI never computes a sum or a status itself. One deliberate exception: the UI decides which strings are hidden in print (`.bk-private`), because that is presentation.

User-facing text is Finnish and lives where it is produced: domain messages in the domain modules, UI labels in the UI modules. Every user-facing message is also explained in the user guide, and [`src/docs.test.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/docs.test.ts) checks that (see [Development](Development)).

## Data flow in Bookkeeper's Helper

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

1. [`ui/bookkeeping/view.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/ui/bookkeeping/view.ts) reads each dropped or picked file into a `Uint8Array` and keeps a list of entries (name, bytes, detected kind). The same file name again replaces the old entry. A second statement replaces the first only after a `confirm()`.
2. On every add or remove, the view calls `runBookkeeping(entries, settings.bookkeeping, settings.salesPoints)` in [`domain/bookkeeping/index.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/bookkeeping/index.ts) and re-renders everything from the result. Nothing is cached between runs.
3. `runBookkeeping` reads every file with `readCsv`, detects its kind from the header ([Recognition rules](Recognition-Rules#file-kind)), parses the first statement and every report, and records a `FileStatus` per file. A file that throws becomes `Tiedostoa ei voitu lukea CSV-tiedostona.`
4. Without a usable statement it returns `result: null` and the notice `Lisää OP:n tiliote.` Without reports it still reconciles (every MobilePay row is then "missing") and adds the notice `Lisää MobilePayn raportit.`
5. Otherwise `bookkeep()` builds the ledgers, reconciles, evaluates the [download gate](Download-Gate), and only when the gate is open produces the cleaned statement and the attachments.

The return type is:

```ts
interface BookkeepingRun {
  files: FileStatus[];               // one per input file: kind, ok, rows, date range, sales points, error
  result: BookkeepingResult | null;  // null without a usable statement
  notice: string | null;             // 'Lisää OP:n tiliote.' / 'Lisää MobilePayn raportit.'
}
```

`BookkeepingResult` extends the `Reconciliation` from [`reconcile.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/bookkeeping/reconcile.ts) (matches, current and previous-year totals, settlements not on the statement, unpaid rows, suspects, ledger errors, counts, notices, rows needing action) with the statement summary, the duplicate count, `cleaned` and `attachments` (both `null` while the gate is closed), the `gate`, `removedCents` and `voucherNetCents`. A future export to [Kitsas](Glossary#kitsas) would start from the same object: `voucher` on each sales point's totals already holds the lines.

### Memory only

File contents and results exist only in the view's closure. [`main.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/main.ts) calls `bookkeepingView.close()`, which drops them, on every route change except to Bookkeeper's Helper itself and to the user guide (so the user can read the guide mid-task and come back). The "Tyhjennä" button drops them too. A generation counter makes a file read that finishes after a reset be ignored.

The report's customer name and phone columns are never read into `ReportRow`; they exist only as raw bytes, which the voucher attachment copies.

## The Taxman

The Taxman follows the same pattern: [`ui/taxman/view.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/ui/taxman/view.ts) keeps the dropped files, the registration tables and the selected events in its closure and calls `runTaxman` in [`domain/taxman/index.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/index.ts) on every change. `main.ts` calls `taxmanView.close()` on every route change except to The Taxman and to the guide; "Tyhjennä" drops the files but keeps the selection.

Unlike Bookkeeper's Helper, The Taxman persists something: the manual decisions (which contain registrants' e-mails or names) and the per-event column mappings, in `localStorage` under `mph-taxman-v1`, until the event is marked checked. They never go into the settings file. It also reads the report's customer name, from its own column setting, into its own payment model; Bookkeeper's Helper's `ReportRow` stays without it. The data flow, the matching rules and the storage lifecycle are on [Payment tracking](Payment-Tracking).

## Routing

[`routing.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/routing.ts) maps the URL hash to a route; [`main.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/main.ts) shows exactly one `<main>` per route.

| Hash | View | `<main>` id |
|---|---|---|
| `#/` (and anything unknown) | Start menu | `menu-view` |
| `#/linkit` | Link Generator | `main` |
| `#/kirjanpito` | Bookkeeper's Helper | `bookkeeping-view` |
| `#/perinta` | The Taxman | `taxman-view` |
| `#/asetukset` | Settings | `settings-view` |
| `#/asetukset/pohja` | Settings, with the instruction template opened | `settings-view` |
| `#/ohje` | User guide | `help-view` |
| `#/ohje/<heading-slug>` | User guide, scrolled to that heading | `help-view` |

Without stored settings (first launch, or stored settings that no longer validate), every route shows the settings view in setup mode, and the top bar hides the Settings and guide links. Saving the settings goes to `#/`.

The user guide is [`docs/kayttoohje.md`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/docs/kayttoohje.md), imported with Vite's `?raw` and rendered by [`ui/help/render.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/ui/help/render.ts) with `marked` (pinned exactly). `headingSlug` follows GitHub's anchor rule, so `[x](#heading)` works on GitHub and becomes `#/ohje/heading` in the app; `../public/ohje/x.png` becomes `ohje/x.png`; a blockquote becomes a notice box; external links open in the system browser.

## Tauri shell and platform differences

The desktop app is the web build inside a Tauri 2 window ([`src-tauri/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/src-tauri)).

- [`tauri.conf.json`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src-tauri/tauri.conf.json): the version is read from `../package.json`; the window has `dragDropEnabled: false`, because otherwise Tauri swallows file drops and the drop zone never sees them; a strict CSP allows only the app's own scripts and styles.
- [`capabilities/default.json`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src-tauri/capabilities/default.json): the save dialog, writing the chosen file, and opening URLs only under `https://mobilepay.fi/*` and `https://github.com/jerealeksanteri/mobilepay-helper/*`. A new external link in the guide needs its URL added here, or it will not open on the desktop.
- [`src/lib.rs`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src-tauri/src/lib.rs): registers the dialog, fs and opener plugins, and the log plugin in debug builds only.

All differences between browser and desktop are in [`services/platform.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/services/platform.ts):

| Function | Browser | Desktop |
|---|---|---|
| `isDesktop` | `false` | `true` when `window.__TAURI_INTERNALS__` exists |
| `saveFile(data, { fileName, filter })` | Blob + `<a download>`; always resolves `true` | Native save dialog, then `writeFile` / `writeTextFile`; resolves `false` when cancelled |
| `openExternal(url)` | `window.open(url, '_blank', 'noopener')` | Opener plugin (system browser), limited by the capability allow-list |

The Tauri modules are imported lazily inside these functions, so the web build never loads them. In the desktop webview `<a download>` and `target="_blank"` do nothing, which is why every download and external link must go through this module.

`main.ts` also cancels `dragover`/`drop` for files outside the drop zone, so a stray drop does not make the webview navigate to the file.
