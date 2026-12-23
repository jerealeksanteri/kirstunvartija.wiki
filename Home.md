> **Note:** This wiki is generated from `docs/wiki/` in the repository. Edits made in the browser are overwritten on the next publish. Change the files in the repository instead.

# Kirstunvartija: technical wiki

Kirstunvartija is a small desktop app for Finnish associations. It has five tools:

- **Maksulinkit** makes MobilePay payment links, QR codes and e-mail-ready payment instructions, with an optional [vakioviite](Glossary#vakioviite) in the link.
- **Vakioviitteet** keeps the association's vakioviitteet and their events ([tapahtuma](Glossary#tapahtuma)) from year to year. The other tools get the event's name, dates and prices from here.
- **Kirjanpito** takes the month's [OP](Glossary#op) bank statement ([tiliote](Glossary#tiliote)) and the MobilePay settlement reports, and:
  - removes the MobilePay payout rows from the statement, byte for byte, so the rest can be imported into [Kitsas](Glossary#kitsas);
  - computes balanced voucher lines per sales point ([myyntipaikka](Glossary#myyntipaikka)), with gross sales split by vakioviite;
  - reconciles every payout ([tilitys](Glossary#tilitys)) on the statement with the report;
  - separates the previous year's sales ([siirtosaamiset](Glossary#siirtosaamiset)) in January;
  - builds a per-sales-point voucher attachment from the original report rows.
- **Maksuvalvonta** checks which of an event's registrants have paid: it matches an MS Forms registration export to the MobilePay report and the statement's incoming transfers, assigns only certain pairs automatically, and lists the rest for the treasurer to decide, with copyable e-mail lists and reminder messages ([Payment tracking](Payment-Tracking)).
- **Perintä** is the treasurer's list of the people whose payment is still expected: one [perintätapaus](Glossary#perintätapaus) per person and event, with the contacts made. The treasurer moves people there from Maksuvalvonta and closes the case when the money has come ([Collection cases](Payment-Tracking#collection-cases)).

The user is the association's treasurer ([rahastonhoitaja](Glossary#rahastonhoitaja)), who is not a programmer and uses the app once a month and after each event's due date. The app and its guide are in Finnish and in English. The guides are in the repository at [`docs/kayttoohje.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/kayttoohje.md) and [`docs/user-guide.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/user-guide.md), and the app shows the one in the chosen language at `#/ohje`. This wiki uses the Finnish names of the tools; the English ones are in the [Glossary](Glossary#names-of-the-tools).

This wiki is for the developer who maintains the app. It explains the rules the code follows, the file formats it depends on, and the promise it keeps: **a MobilePay row leaves the statement only when the same money is on a voucher line** ([Download gate](Download-Gate)).

## Pages

| Page | What it covers |
|---|---|
| [Glossary](Glossary) | The Finnish terms used everywhere else |
| [Architecture](Architecture) | Folders, the domain/UI split, data flow, the database and startup, asking the user, routing, the Tauri shell |
| [File formats](File-Formats) | The OP statement and the MobilePay report: columns, encoding, formats, row types, sources |
| [Recognition rules](Recognition-Rules) | How files, MobilePay statement rows, references and row types are recognised |
| [Settlements and reconciliation](Settlements-and-Reconciliation) | Saldo chain, joining files, settlement periods, matching, totals, voucher lines, the year boundary |
| [Payment tracking](Payment-Tracking) | Maksuvalvonta: events, reading the files and Forms exports, column mapping, matching tiers, several events on one vakioviite, decisions and their storage; Perintä's collection cases |
| [Download gate](Download-Gate) | The app's most important promise and every condition that blocks downloads |
| [Byte-exact outputs](Byte-Exact-Outputs) | How the cleaned statement and the voucher attachment are cut from the original bytes |
| [Settings](Settings) | Bookkeeping and Maksuvalvonta settings, defaults, validation, the transfer file and storage keys |
| [Testing](Testing) | Running the tests, what each covers, fixtures, retaking the guide's screenshots |
| [Build and release](Build-and-Release) | Development setup, builds, releases and wiki publishing |
| [When formats change](When-Formats-Change) | What to do when MobilePay or OP change their files |
| [Development](Development) | Rules for changes, pull requests and commits |

## Ground rules in one paragraph

All money is integer cents. File contents live only in memory and are never written to storage, disk or the console, except the files the user saves. There are two exceptions for personal data, both in the local database only: Maksuvalvonta's manual decisions, until the event is marked checked, and Perintä's cases, until the treasurer closes them. The repository is public, so it holds only invented data. When the app does not recognise something, it shows it instead of guessing. Details are on [Development](Development).
