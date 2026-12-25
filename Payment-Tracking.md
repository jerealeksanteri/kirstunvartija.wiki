# Payment tracking

Maksuvalvonta is the app's payment tracker, at `#/maksuvalvonta`. The treasurer ([rahastonhoitaja](Glossary#rahastonhoitaja)) selects events ([tapahtuma](Glossary#tapahtuma)) whose due date has passed, drops the MobilePay report, optionally the [OP](Glossary#op) statement ([tiliote](Glossary#tiliote)), and one MS Forms registration export per event. The tool matches every registration ([ilmoittautuminen](Glossary#ilmoittautuminen)) to the payments and says who has paid, who has not, and which payments need a person to decide.

The design spec is [`2026-12-17-the-taxman-design.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/superpowers/specs/2026-12-17-the-taxman-design.md) (Finnish). Events, several events on one [vakioviite](Glossary#vakioviite) and the database came later, in [`2026-12-23-vakioviitteet-tietokanta-design.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/superpowers/specs/2026-12-23-vakioviitteet-tietokanta-design.md). Perintä and its collection cases are in [`2026-12-23-perinta-design.md`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/docs/superpowers/specs/2026-12-23-perinta-design.md). This page describes the rules as built, including the refinements made during implementation.

The guiding rule: **a wrong "paid" is the worst failure.** A wrong "unpaid" is noticed when the person replies to the reminder; a wrong "paid" silently loses the money. So only certain pairs are assigned automatically, and everything else is a suggestion or a list.

Code: [`src/domain/taxman/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/src/domain/taxman) (pure functions, tested) and [`src/ui/taxman/`](https://github.com/jerealeksanteri/kirstunvartija/tree/main/src/ui/taxman) (rendering only). Kirjanpito is not changed: Maksuvalvonta reuses its CSV reader, file detection and parsers, and reads its extra columns from the same records.

## Data flow

```mermaid
flowchart LR
  cat["Catalogue: vakioviitteet, events, links"] --> events["buildEvents"]
  events --> sel["Selected events"]
  pay["OP and MobilePay CSV (bytes)"] --> read["readPaymentFiles"]
  reg["Forms XLSX or CSV (bytes)"] --> table["readRegistrationTable"]
  table --> map["suggestMapping / stored mapping"]
  map --> regs["buildRegistrants"]
  sel --> run["runTaxman"]
  read --> run
  regs --> run
  state["Decisions and used payments"] --> run
  cat -->|"catalogueInputs"| run
  run --> match["matchEvents"]
  match --> res["TaxmanRun: files, notices, one EventResult per event"]
```

1. [`ui/taxman/view.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/taxman/view.ts) builds the events from the catalogue ([`events.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/events.ts)) and shows the selection and the download range.
2. Payment files go into one shared drop zone; each selected event has its own registration drop target, so a file never has to be guessed to an event. The pickers offer `.csv` and `.xlsx`/`.csv`, but every dropped or picked file is passed to the readers, so a wrong file shows its message (`Tuntematon tiedosto. …` in the file list, or the unreadable-registration message) instead of vanishing. A registration file is read once, when it is dropped, and its mapping is taken from storage or suggested.
3. On every change the view calls `runTaxman` in [`index.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/index.ts) with the selected events, the payment files, the registration tables and mappings, what the matching needs of the whole catalogue (`catalogueInputs`), the stored decisions, the used payments, the settings and today's date. Nothing is cached between runs. When the payment files contained identical rows, the file list says `N päällekkäistä riviä ohitettu.` (`TaxmanRun.duplicates`).
4. `runTaxman` reads the payment files, builds each event's registrants, calls `matchEvents` in [`match.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/match.ts) and collects the run-level notices.

```ts
interface TaxmanRun {
  range: { from: string; to: string };               // the download range
  files: PaymentFileStatus[];                        // kind, ok, rows, date range, error, coverage note
  duplicates: number;                                // payment rows dropped as duplicates (not shown in the UI)
  notices: string[];                                 // missing OP / MobilePay, unknown row types, payments left out
  match: MatchResult | null;                         // null without a usable payment file or selected event
}
```

Without any usable payment file the run stops with `Lisää MobilePayn raportti tai OP:n tiliote.` An event without a registration file (`Lisää tapahtuman ilmoittautumiset.`), with an unreadable one, or with a mapping that is not ready (`Valitse sarakkeille roolit, niin maksut tarkistetaan.`) is "not ready": it gets a card with the reason. When its vakioviite has only this event, its payments are listed as paid without registering, and it takes part in nothing else; with several events the [not-ready rule](#events-that-are-not-ready) applies.

Like Kirjanpito, file contents, registrants and results live only in the view's closure. [`app.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/app.ts) calls `taxmanView.close()` on every route change except to Maksuvalvonta itself, to Perintä and to the user guide. "Tyhjennä" drops the files but keeps the selection and the decisions.

## Events

An event belongs to one vakioviite, and a vakioviite can have an event every year. The user adds both on the Vakioviitteet page; the model and its rules are in [`domain/catalogue.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/catalogue.ts):

- An event has an `id`, a `reference`, a `name`, a `start`, an optional `due` and a `status` (`unchecked` or `checked`). Two events of one reference cannot start on the same day, because the start tells them apart.
- A link belongs to an event (`eventId`), directly to a vakioviite (`reference`, a "direct link"), or to neither. A new direct link can be made only while the vakioviite has no events.
- Decisions, mappings and used payments are stored by event id, so two years never mix.

`buildEvents(catalogue, today)` adds what the event's own links tell:

| Field | Source |
|---|---|
| `title`, `label` | The name, with the dates when the vakioviite has several events; the label also has the reference |
| `pricesCents` | The distinct link amounts in cents, ascending |
| `salesPoints` | The distinct link sales point numbers |
| `linkUrl` | The newest link's URL, only when the event has one price (for `{linkki}`) |
| `selectable`, `blockedReason` | An unchecked event is selectable when it has a due date before today and at least one link |

The blocked reasons, in this order: `Ei eräpäivää – lisää eräpäivä Vakioviitteissä.`, `Ei maksulinkkejä – tee tapahtumalle linkki, jotta hinta tiedetään.`, `Eräpäivä ei ole vielä mennyt.` Events are sorted by due date (none last), then by `compareEvents`: reference (shorter first, then lexically), start, id.

**Download range** (`downloadRange`): from the earliest `start` of the selected events (today if none) to today. The instructions list the event sales point from the settings and every other [myyntipaikka](Glossary#myyntipaikka) that **any** link on the selected references uses (`otherSalesPoints`), also another year's link, because a payment to a selected event may have come through it. Today is the end because the MobilePay report only has completed payments and OP often books an incoming transfer on the next banking day; the view says so.

### A payment's own event

A payment carries only the reference, so the date decides which event it belongs to. `ownEvent` in [`own-event.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/own-event.ts) gives the latest event of the reference that had started by the payment date. A payment before the first start belongs to the first event, and an event without a start (only moved from the old version) is the first.

The due date does not end an event: a late payment still belongs to it, until the next event starts. That is why the guide tells the treasurer to set the start to the day the links are sent.

## Reading the payment files

[`payments.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/payments.ts) turns the OP and MobilePay files into one list of `TaxPayment`:

```ts
interface TaxPayment {
  id: string;                        // see below
  channel: 'mobilepay' | 'transfer';
  kind: 'payment' | 'refund';
  date: string;                      // ISO booking date
  amountCents: number;               // refunds negative
  payerName: string;                 // MobilePay: Asiakkaan nimi, OP: Saaja/Maksaja
  texts: string[];                   // MobilePay: [Viesti], OP: [Viite, Viesti]
  salesPoint: string | null;         // MobilePay only
}
```

Each file is read with Kirjanpito's `readCsv`, `detectKind`, `parseStatement` and `parseReport`, so a broken file gets exactly the same message as there ([Recognition rules](Recognition-Rules#file-kind)) and only that file is skipped. Both parsers return one row per `table.records` entry in the same order, which a test pins, so the extra columns are read from the same record by index.

- **OP:** only incoming rows (`amountCents > 0`) of kind `other` are payments: MobilePay payouts and the rows that only look like payouts are left out by the existing recognition rules. `Saaja/Maksaja`, `Viesti` and `Arkistointitunnus` are read in addition (their names are already OP column settings). Unlike Kirjanpito, several statements are allowed, because ranges may overlap.
- **MobilePay:** `Toteutunut` rows ([Toteutunut](Glossary#toteutunut)) are payments and `Hyvitys` rows are refunds ([hyvitys](Glossary#hyvitys)); the type names come from the bookkeeping settings. Every other known type (fees, payouts, top-ups, credit notes, corrections) is skipped; unknown types are counted for the notice `Raportissa on N riviä tuntematonta tyyppiä, joita ei tarkistettu.` The customer name and the PSP reference are read from columns named in Maksuvalvonta's settings (defaults `Asiakkaan nimi` and `PSP-viite`), not from `mpColumns`: adding them there would make `detectKind` call a report without them unknown in Kirjanpito too. If either is missing: `Raportista puuttuu sarake <nimi>, jota Maksuvalvonta tarvitsee. Lataa raportti uudelleen ja valitse latauksessa Henkilökohtaiset tiedot.` Both columns only exist in a report downloaded with [Henkilökohtaiset tiedot](Glossary#henkilökohtaiset-tiedot).
- **Coverage note:** when a file's rows start more than 7 days after the download range starts or end more than 7 days before today: `Tiedoston rivit kattavat vain ajan … – tarkista, että latasit koko aikavälin.` It is a note, not an error, because quiet weeks have no rows.
- **Notices:** `Tilisiirtoja ei tarkistettu, koska OP:n tiliotetta ei ole lisätty. …` without a statement, `MobilePay-maksuja ei tarkistettu, …` without a report.

### Payment ids and duplicates

| Source | Id |
|---|---|
| OP row with an archive id | `op:<Arkistointitunnus>` |
| OP row without one | `op#<fnv1a of booking date, amount, reference, message and payer>` |
| MobilePay sale with a PSP reference | `mp:sale:<PSP-viite>` |
| MobilePay refund with a PSP reference | `mp:refund:<PSP-viite>` |
| MobilePay row without one | `mp#<fnv1a of Kirjanpito's ReportRow.key>` (every field except the name, the phone and the payment solution) |

The row type is part of the MobilePay id because the Vipps MobilePay documentation says a refund has its own PSP reference but does not say it never equals a capture's. Rows with the same id are the same payment: overlapping reports and statements are counted once. Decisions refer to these ids, so they survive a run with a different date range. The one exception is a MobilePay row without a PSP reference: version 2.2.1 left the payment solution out of the key, so such a row got a new id, and decisions saved for it before that no longer apply. Every sale and refund in Vipps MobilePay's example reports has a PSP reference, so this should be rare. `fnv1a` is in [`hash.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/hash.ts).

## Registration files and the XLSX reader

[`registrations.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/registrations.ts) reads a registration file into a `Sheet` (`{ header, rows }`, all strings):

- a zip file (`PK\x03\x04`) is read as XLSX;
- a non-zip file named `.csv` is read with `readCsv`;
- any other non-zip file is refused: an old binary `.xls`, a renamed `.xlsx` that is not one, a PDF or anything else;
- a header with no names, or any exception, gives `Ilmoittautumistiedostoa ei voitu lukea. Tallenna se Excel-muodossa (.xlsx) tai CSV:nä.`

Duplicate header names get a suffix (`Nimi`, `Nimi (2)`), and blank rows are dropped.

[`xlsx.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/xlsx.ts) is a small synchronous reader on top of fflate's `unzipSync` (pinned at 0.8.3). It has no DOM: `DOMParser` is not available in the node tests, and the domain does not use the DOM, so XML is read with a few regular-expression scanners.

- **The first sheet:** the first `<sheet>` in `xl/workbook.xml`, its `r:id` resolved through `xl/_rels/workbook.xml.rels` (so a sheet file not called `sheet1.xml` works).
- **Cells:** shared strings (`t="s"`, from `xl/sharedStrings.xml`), inline strings (`inlineStr`), formula strings (`str`), booleans (`b`, as `TRUE`/`FALSE`) and numbers (as written). Rich text runs (`<r><t>`) are concatenated and phonetic runs (`<rPh>`) skipped. XML entities, numeric ones included, and Excel's `_xHHHH_` escapes are decoded.
- **Positions:** a cell's column comes from its `r` reference (`C5`), so empty cells that Excel leaves out land in the right column; rows are padded to the header's width.
- **No date conversion:** Forms' start and completion times stay serial numbers. They are not needed for matching, and the mapping suggests ignoring them.

The internal `XlsxError` messages never reach the user; any failure becomes the message above.

## Column mapping

The mapping (`FormMapping` in [`mapping.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/mapping.ts)) gives each header a role and, for price columns, each distinct value an amount in cents.

| Role | Meaning |
|---|---|
| `ignore` | Not used |
| `email` | E-mail; with several columns the first non-blank value that is not `anonymous` is used |
| `name1`, `name2`, `name3` | Name sources. Columns with the same source are joined (first names + surname); separate sources are alternative names, and matching uses the best. A value `anonymous` (any case, trimmed), which an anonymous Forms response has in the login name column, counts as empty, so it is never the display name or `{nimi}` |
| `price` | Price class; the amounts of several price columns are added up |
| `payerName` | A "payer, if different" field; compared with the payer's name only |
| `id` | The Forms response number; the registrant id when there is no e-mail |

**Suggestions** (`suggestMapping`), comparing headers lower-cased and without accents:

- **Login columns:** an exact `sähköposti`/`email` and `nimi`/`name`, preceded only by id and time columns, are Forms' login columns: e-mail and name source 1. The UI marks them "(kirjautuminen)".
- Other headers by substring: `nimi`, `name`, `etunime`, `first`, `sukunime`, `last`, `surname` → name source 2; `sahkoposti`, `email`, `e-mail` → e-mail; exactly `id` or `tunnus` → id; `aloitusaika`, `start time`, `valmistumisaika`, `completion time`, `viimeksi muokattu`, `last modified` → ignore.
- **Anonymous form:** when a login column is missing or more than half of the login e-mails are `anonymous`, the note `Lomake ei vaadi kirjautumista – nimet otetaan lomakkeen kentistä, eikä sähköpostia ole kaikilla.`
- **Price columns** are never suggested from the header. With two or more event prices, an otherwise ignored, non-time column with at most 12 distinct non-empty values, one of which contains an event price, is suggested as a price column. The limit keeps a column of names or free text from being suggested (and its answers from being stored as price values).
- **Price values** (`suggestPrices`): the first number followed by `€`, `e` or `eur`, else a value that is only a number, counts if it equals an event price (`Jäsen (15 €)` → 15,00 €). Event prices are above 0, so 0 € is never suggested. A blank value gets no amount, and anything else stays unset too.

**Price safety:** an answer without an amount, the blank answer included, never becomes 0 €. Its registrants get `expectedCents: null` (status `unchecked`, "Summa tarkistamatta") and the warning `Hintaluokalle "…" ei ole annettu summaa.`, where a blank answer is shown as `(tyhjä)`. 0 € only comes from an amount the treasurer typed: `parsePrice` accepts 0 for any answer, unlike the amount of a link or of a case in Perintä.

**Confirmation** (`FormMapping.pricesConfirmed`, `FormMapping.suggested`): suggested amounts are only suggestions, and only the **Vahvista summat** button confirms them (`confirmPrices`, which also empties `suggested`). `suggested` maps a price header to the values whose amount is still an unconfirmed suggestion; the UI shows an "ehdotus" badge on exactly those.

- A fresh `suggestMapping` (with or without a template) gives `false` and lists every suggested value.
- A typed amount (`changePrice`) is the treasurer's own: it leaves `suggested` but does not confirm the other rows.
- `changeRole` to or from `price` sets the flag back to `false`; a new price column lists only the amounts that came from the suggestion. `completeMapping` does the same when a new header becomes a price column; otherwise a stored mapping keeps its value.
- `parseState` reads a missing or invalid flag as `false`. For such mappings, stored before the flag existed, every stored amount counts as a suggestion, and a blank answer's 0 € is dropped because it came from the old automatic default (with a boolean flag stored, a blank 0 € was typed and stays). These mappings must be confirmed once.
- "Summat vahvistettu." shows only when the prices are confirmed and every option has an amount (`pricesComplete`); otherwise the warnings speak.

The flag matters only for an event with two or more prices.

**Readiness:** at least one name column, and a price column when the event has two or more prices (`Valitse sarakkeille roolit, niin maksut tarkistetaan.`). Then, for an event with two or more prices, confirmed prices (`Tarkista hintaluokkien summat ja vahvista ne, niin maksut tarkistetaan.`). Otherwise the event is not ready.

**Registrants** (`buildRegistrants`): one per row, with the 2-based spreadsheet row, the display name (first name source), e-mail, name sources and payer source as word sets ([names](#names-and-tiers)), and the expected amount: the single price for a one-price event, else the sum over the price columns (`null` when a value has no amount). Warnings, each listed once: `Ilmoittautuneella ei ole nimeä. (rivi n)`, `Sama sähköposti on ilmoittautunut useammin kuin kerran. (…)`, `Hintaluokalle "…" ei ole annettu summaa.` and `Odotettu summa … ei ole yksikään tapahtuman linkkien hinnoista.` The last one is a note, not an error, because added-up price columns need not equal any link price. `buildRegistrants` adds the confirmation check to `previewRegistrants`, which builds the same rows without it: the mapping preview uses that, so the treasurer sees the expected amounts before confirming.

**Registrant id**, under which decisions are stored: the lower-cased e-mail (when present and not `anonymous`), else `id:<response number>`, else `nimi:<sorted name words>`. The second and later rows with the same id get ` #2`, ` #3`, …, so a double registration keeps both rows.

**Storage and templates:**

- The event's mapping is stored under its id as soon as the user changes it. Of the price values, `setMapping` keeps only those with an amount (a typed 0 € included), never every distinct answer; `pricesConfirmed` and `suggested` (only values that have an amount) are stored with them. The next time a file is dropped for that event the stored mapping is used, completed by `completeMapping`: headers the stored mapping has no role for get the suggested role (and, for a price column, the suggested prices); stored roles and prices stay.
- "Tallenna pohjaksi" saves a `MappingTemplate` to the settings: a name and the non-ignored roles by header, never prices or values (`templateFrom`). Saving a template with an existing name replaces it.
- For an event without a stored mapping, the template whose headers are all in the file and that has the most headers is applied (the first one on a tie): `Käytetään pohjaa "…".` Its prices are suggested afresh from the event's prices.

## Matching

[`match.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/match.ts) decides which registrant each payment belongs to. One payment goes to at most one registrant; a registrant can have several payments, which are added up.

### Which payments take part

- MobilePay payments from the event sales point (a setting) and from the sales points of the selected events' links. A payment that carries the reference of a selected event is also accepted from the sales point of any link on that reference (`referencePoints`): another event's link or a direct one.
- OP payments as read above.
- Payments that a checked event has already used are left out ([used payments](#used-payments)).
- Payments taken by a manual decision are out of the automatic processing entirely (see [order](#processing-order)).

### References in free text

`findReferences(text, known)` in [`references.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/references.ts) finds known references in a payment's texts (MobilePay `Viesti`; OP `Viite` and `Viesti`, joined):

1. Runs of digit groups separated by single spaces or no-break spaces (`\d+(?:[  ]\d+)*`).
2. Every contiguous sub-sequence of groups in a run is joined and stripped of leading zeros, and kept if it is a known reference. So `18 34` and `1834 2026` find `1834`, but a longer number such as `9918340` does not.
3. Known references are **all** vakioviitteet of the catalogue, archived ones and ones without events included. An arbitrary number with a valid check digit is never accepted, so a phone number or an amount does not look like a reference.
4. Letters may touch the digits (`1834Matti`).

This is deliberately looser than Kirjanpito, which counts a payment for a reference only when its whole message is a valid reference ([Recognition rules](Recognition-Rules#vakioviite-in-a-payments-message)). The result card says so in a note, because Maksuvalvonta's received amount for a reference can be higher than the bookkeeping's reference split for it.

How many references were found decides the path:

| Found | Path |
|---|---|
| none | Stage 2 (payments without a reference) |
| exactly one, own event selected and ready | Stage 1 in that event, or [cross-assignment](#cross-assignment) |
| exactly one, own event not selected | Suggested to an [earlier event](#several-events-on-one-vakioviite) of the reference, or counted for `N maksua kuuluu tapahtumiin tai vakioviitteisiin, joita ei valittu.` A transfer is counted only when a selected event has the same reference |
| own event selected but not ready, reference with several events | The [not-ready rule](#events-that-are-not-ready) |
| two or more, at least one own event selected | Listed in every selected named event's unregistered (❓) list, never assigned automatically, and **not counted in any event's received total** (so the same money is never counted twice); the UI adds `Maksussa on useamman tapahtuman viite.` |

### Names and tiers

[`names.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/names.ts) turns a name into a set of words: lower-cased, accents removed (`NFD`, combining marks dropped, so ä → a and é → e), split on anything that is not `a`–`z` (punctuation, digits and hyphens split: Anna-Liisa → anna, liisa), de-duplicated and sorted. Word order, case and extra words in the payer's name do not matter, because the registrant's words must be found in the payer's words, not the other way round.

A payment has two payer sources: the payer's name and the words of its message (references and digits drop out). A registrant's name sources are compared with both, its payer source only with the payer's name; the best tier wins.

| Tier | Condition (registrant words R, payer words P) |
|---|---|
| certain | R has at least two words and every one is in P |
| likely | R has at least two words; all but one are in P, and that one is close to a P word not already used: one edit apart (both at least 4 letters) or a prefix of it, either way (the shorter at least 3 letters, Jere ~ Jeremias) |
| weak | At least one R word of 3 or more letters is in P |
| none | Otherwise |

A one-word name can never be certain: one word matches too many people. The app does not know which word is the surname, so "only the surname matches" becomes "part of the name matches" (weak).

### Processing order

`matchEvents` runs in four steps:

1. **Decisions** (manual) are applied first, over all selected events in `compareEvents` order. An `assign` locks the payment to the registrant (the first one wins, so when one payment is assigned in two events the smaller reference or the earlier year wins, whatever the UI order); a `reject` removes the pair and marks the payment as rejected in that event; a `resolveRegistrant` adds a note; then each `resolvePayment` moves a still free payment to the event's resolved list. Decisions override everything else: sales point, date window and references. Decisions naming a payment or registrant that is not in this run are ignored. After this the [used payments](#used-payments) that no decision took leave the run.

   **Conflicts (R12):** `addDecision` keeps a payment's `assign`/`resolvePayment` in one event only, but stored state can still hold one payment decided under two events. `MatchResult.conflicts` lists every payment of this run that has an `assign` or `resolvePayment` under two or more events of the input decisions (selected or not), with the event ids (in `compareEvents` order) and the `winner`: the event whose decision was applied (assignments before resolutions, then the event order). A payment whose decisions were applied nowhere (for example only unselected events) is not listed. Sorted by payment id. The UI shows `Sama maksu on päätetty useammassa tapahtumassa (…). Se lasketaan tapahtumaan …. Poista ylimääräinen päätös.` above the cards, naming the events by title, with the payment's payer, amount, date and channel and a "Poista ylimääräinen päätös" button that removes the other events' decisions of that payment after a confirmation (`Poistetaanko maksun päätös tapahtumista …? Maksu lasketaan sen jälkeen vain tapahtumaan ….`, plus `Tapahtumaa <nimi> ei ole valittu, joten et näe sen päätöstä nyt.` for each losing event that is not selected, since its decision could win if it were); "Kumoa" in the winning event moves it to the other event instead.
2. **Stage 1:** payments with exactly one reference whose own event is selected, per event, with cross-assignment.
3. **Late payments:** payments whose own event is not selected or not ready, against the unpaid registrants of earlier events of the same reference.
4. **Stage 2:** payments without a known reference, against the registrants not yet covered.

### Assignment within an event

The candidates of an event are its stage 1 payments (and cross-assigned ones). For each candidate every registrant gets a tier; a rejected pair scores `none`.

1. **Order:** payments by their best tier (certain first), then by date and id, so the surest pairs are locked first.
2. **Pool:** the registrants at the payment's best tier, minus those already covered (locked payments ≥ expected amount, or any payment when the expected amount is unknown). If all are covered, they all stay in the pool.
3. **Pick:** with one registrant in the pool, that one. With several, the one whose remaining amount equals the payment, if exactly one does. Otherwise no pick: a suggestion listing the whole pool, `Kaksi yhtä hyvää vaihtoehtoa.`
4. **Automatic assignment** happens only when **all** of these hold:
   - the tier is certain;
   - the pool had exactly one registrant before the amount rule (a tie broken only by the amount is a suggestion with the one picked registrant);
   - this is the payment's own event (not cross-assigned), and nothing else could claim the payment ([below](#several-events-on-one-vakioviite));
   - the payment is not decided in another event, selected or not;
   - it is a payment, not a refund;
   - the payment has no `reject` decision in this event (a rejection signals doubt, so the remaining candidate is never assigned automatically).

   Everything else with a pick is a suggestion. A sole registrant who is already covered can still be assigned automatically; it then shows as an amount deviation (for example a double payment), never as a silent "paid".
5. A payment whose best tier is `none` goes to the event's unregistered (❓) list.

Weak suggestions are shown in their own group in the UI.

### Stage 2: payments without a reference

- **Window:** a payment without a reference is a candidate for an event only if its date is between the event's `start` (no limit if empty) and today. Payments with a reference are not limited by date, because the reference decides.
- **MobilePay:** only payments of the event sales point. In each selected, ready event whose window contains the date, the payment is compared with the registrants not yet covered and not resolved; at least weak gives a suggestion (with the same pick and tie rules). Several events can each get a suggestion; accepting it in one makes it a decision, which takes the payment out of the others. Outside every window it is ignored.
- **OP:** only payments (not refunds), and only in the events whose window contains the date and whose price the amount is a positive multiple of; there the same comparison applies. Other OP rows without a reference are shown nowhere: the account has plenty of unrelated income.
- **Unmatched:** a candidate (MobilePay inside some window, OP inside the window of an event it is a price multiple of) with no suggestion anywhere goes to the run-level list `unmatchedNoRef`, shown as `Viitteettömät maksut, joille ei löytynyt ilmoittautunutta` with a Kanava column. From there either channel can be linked to any ready event's registrant or resolved. Without it, an unmatched transfer at a ticket price would vanish, which is the failure the spec warns about.

Stage 2 is never automatic.

### Cross-assignment

Cross-assignment ([ristikohdistus](Glossary#ristikohdistus)) handles a payment made with the wrong event's reference. If a payment's own event is the selected event X, X is ready, the payer's best tier among X's registrants is below likely, and in other selected, ready events Y it is at least likely, the payment becomes a candidate in every such Y (not in X) with the reason `Maksussa on tapahtuman X viite.`, or `Maksu tuli tapahtuman X aikana.` when Y has the same reference. It is never automatic there. When a suggestion in Y is rejected, the pair scores `none`; once no Y is left at likely, the payment goes back to X: to X's unregistered list, or a weak suggestion there.

### Several events on one vakioviite

When a vakioviite has several events, the date only says which event a payment *probably* belongs to: last year's ticket can be paid after this year's event has started. Three rules keep that from becoming a wrong "paid":

1. **Automatic only when nothing else could claim the payment.** Besides the conditions above, every earlier event of the reference must be checked, and the reference must have no direct links (`gateReason`). Otherwise the pick is a suggestion with the reason.
2. **The own event is selected, but the name fits only another selected event of the reference** (at least likely there, below likely here): the payment is suggested to that other event. This is [cross-assignment](#cross-assignment) within one reference.
3. **The own event is not selected:** the payment is compared with the unpaid registrants of the earlier selected events of the reference. At least weak gives a suggestion; otherwise the payment is counted in the notice about unselected events.

**The sales point rule.** A payment accepted only because some other link on the reference has its sales point is never automatic. When the vakioviite has only one event and no other link has that sales point, the payment came to the event sales point and can be for this event only, so the rule does not apply.

**The decided-elsewhere rule.** A payment that is assigned or resolved in an event that is not selected, whichever its reference is, is never automatic, and every suggestion of it says so, because accepting the suggestion removes the earlier decision. The same goes for a decision in another selected event, whichever its reference is, that could not be applied (the event is not ready, or the registrant is not in the file). When a payment decided in an unselected event is not suggested, its money belongs to that event:

- with one reference, it is counted in the notice about unselected events, not in this event's unregistered list or received total;
- with several references, it stays listed in the events of the references other than the deciding event's, as it is in no received total. When none of those events is ready, it is counted in the notice;
- without a reference, it stays in `unmatchedNoRef`, which is in no total either.

A suggestion has one reason. When several apply, the first of these is shown:

| Order | Reason | When |
|---|---|---|
| 1 | `Maksu on jo liitetty tapahtumaan ….` | Decided in another event, selected or not |
| 2 | `Maksu tuli tapahtuman … aikana.` / `Maksussa on tapahtuman … viite.` | Suggested outside its own event: same reference / another reference |
| 3 | `Kaksi yhtä hyvää vaihtoehtoa.` | No single pick |
| 4 | `Maksu tuli myyntipaikkaan, jota ei ole tapahtuman … linkeissä.` | The sales point rule |
| 5 | `Samalla viitteellä on avoin tapahtuma … – tarkista, kumpaan maksu kuuluu.` | An earlier event is unchecked |
| 6 | `Viitteellä on myös linkkejä ilman tapahtumaa – tarkista, mistä maksu on.` | The reference has direct links |

### Events that are not ready

A selected event whose registrations are missing or whose mapping is unfinished has nothing to compare payments with, and its card shows no lists. If its vakioviite has other events, silently keeping the payments there would hide them. So a payment whose own event is not ready is

1. suggested to the other ready events of the reference where the name is at least likely;
2. otherwise compared with the unpaid of the earlier ready events, as in rule 3;
3. otherwise counted in `N maksua kuuluu valittuihin tapahtumiin, joiden ilmoittautumiset puuttuvat tai ovat kesken.`

### Every payment is accounted for exactly once

A payment that takes part ends in exactly one place: assigned to a registrant, suggested, in an unregistered list, resolved, in the unmatched list, or in one of the counts (used, unselected, not ready). The same payment may be suggested in several events, and a payment with several references is in the list of each selected event it names, but never in two different kinds of place. Money that is in none of them would be lost without anyone noticing.

[`same-reference.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/same-reference.test.ts) pins this in `every payment ends in exactly one place`: it runs one mix of payments through every combination of selected events, checked or unchecked earlier event, direct links and missing registrations. Add a payment to the mix when you add a rule.

### Amount check

`amountStatus(expected, payments, prices)` over the registrant's locked payments (automatic and decided), checked in this order:

| Status | Condition | Message |
|---|---|---|
| `paid` | Expected 0 and the sum 0, with or without payments (nothing to chase) | — |
| `unpaid` | No payments, or the sum ≤ 0 | — |
| `unchecked` | Expected amount unknown | — (UI: "Summa tarkistamatta") |
| `paid` | Sum = expected | — |
| `short` | 0 < sum < expected | `Maksettu … / odotettu … – puuttuu ….` |
| `double` | Two or more positive payments and the sum is a multiple of the expected amount | `Maksettu kahdesti – palauta ylimääräinen maksu.` |
| `multiple` | One positive payment that is at least twice one of the event's prices and a multiple of it | `Maksu on … – maksoiko useammasta lipusta?` |
| `over` | Any other sum above expected | `Maksettu …, odotettu ….` |
| `resolved` | The registrant was marked resolved (overrides the above) | the note |

A refund only counts when the user links it to a registrant; it then reduces the sum. A group payment is not split: the payment is linked to one registrant (who then shows `multiple`), and the others are marked resolved with a note.

### Totals

Per event (`EventTotals`):

- **expected:** the sum of the expected amounts of the registrants that are not resolved (an unknown amount counts as 0; `unmapped` gives their number);
- **received:** the payments locked to registrants (automatic and decided) plus the unregistered payments that carry **this event's reference and no other** and have it as their own event. Not included: open suggestions, payments with several references, resolved payments and rejected ones. The guide says so, because the treasurer compares this number with the event's project in [Kitsas](Glossary#kitsas).
- **channels:** received split into MobilePay with this event's reference, MobilePay without it (no reference, or another reference after a cross-assignment was accepted) and transfers, each with a count;
- **beside received:** `multiRef`, the payments in this event's unregistered list that carry several known references (those R11 keeps out of received), and `resolved`, this event's resolved payments, each with a count and a sum. The summary shows them under "Saatu" when not zero: `Lisäksi usean tapahtuman viitteellä: N kpl, X €` and `Lisäksi selvitetyiksi merkittyjä maksuja: N kpl, X €`, each with a copy button;
- **counts:** paid, suggestions, unpaid, unregistered, deviations (`short`, `double`, `multiple`, `over`, `unchecked`) and `resolvedRegistrants` (registrants marked resolved, shown as `Selvitetyksi merkittyjä ilmoittautuneita N (ei mukana odotetussa summassa).`).

`EventResult.rejected` lists the payments with a reject in the event that are in none of this event's lists, not taken by a decision and not in the run-level unmatched list (for example a payment suggested in another event, or one that a rejected cross-assignment sent back to its own event), so that their "Kumoa" stays reachable on this card.

### Determinism

The same input in any file order gives the same result:

- payments are sorted by date, then amount, then id, both after reading and before matching;
- registrants by row, then id; events by due date, then `compareEvents`; decisions are applied in `compareEvents` order;
- the assignment order is best tier, date, id; every output list is sorted by date, amount and id;
- duplicates are dropped by id, never by position.

The domain never reads the clock: "today" is an ISO string parameter, and new ids are injected.

## Decisions and storage

### Decision types

```ts
type Decision =
  | { type: 'assign'; paymentId: string; registrantId: string }
  | { type: 'reject'; paymentId: string; registrantId: string }
  | { type: 'resolvePayment'; paymentId: string; note: string }
  | { type: 'resolveRegistrant'; registrantId: string; note: string };
```

Decisions are stored by event id. `addDecision` in [`store.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/store.ts) keeps them consistent:

- `assign` removes every other `assign` and `resolvePayment` of the same payment (in all events) and the `reject` of the same pair in this event;
- `reject` removes the `assign` or `reject` of the same pair in this event;
- `resolvePayment` removes every `assign` and `resolvePayment` of the same payment;
- `resolveRegistrant` replaces the registrant's earlier note in this event.

An automatically assigned payment can be corrected with "Ei kuulu tälle" next to it in the registrant's payments (Maksettu and Summapoikkeamat). It stores a `reject` of that pair, so by the rule above the payment is no longer automatic: it becomes a suggestion for another registrant or goes to the unregistered list or "Hylätyt ehdotukset", where "Kumoa" on "Hylätty ehdotus" brings the automatic assignment back.

"Kumoa" removes one decision (`removeDecision`); on a rejected payment it removes all of its rejects in the event at once. Each decision is stored at once and the run is recalculated.

"Liitä ilmoittautuneeseen…" on a payment in an event's unregistered (❓) list or in the run-level unmatched list offers the registrants of every ready event, grouped by event; the `assign` is stored under the chosen registrant's event. A resolved registrant (`resolveRegistrant`) is no longer a stage 2 candidate, so payments without a reference are not suggested to them; stage 1 still treats them as candidates.

### Lifecycle

Checking and reopening are in [`lifecycle.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/lifecycle.ts). The status, the decisions and the used payments change in one save.

1. A decision is stored as soon as it is made, so an interrupted check can continue later with the same files.
2. "Merkitse tarkistetuksi" asks for confirmation (`Merkitäänkö … tarkistetuksi? Tapahtuman tallennetut päätökset (N kpl) poistetaan.`, and when someone who owes has no [collection case](#collection-cases), `N maksamatonta tai vajaasti maksanutta ei ole perinnässä. Heidän tietonsa eivät säily.`), then sets the event to `checked`, deletes **all** its decisions, so personal data does not stay, and remembers some of the payments as [used](#used-payments).
3. "Sulje tarkistamatta" in the event list does the same without a run, also for an event that cannot be selected. It is for an event that was checked elsewhere or will not be checked; an open earlier event would otherwise keep the next one's payments from being automatic.
4. "Avaa uudelleen" sets the event back to `unchecked` and forgets its used payments. The deleted decisions do not come back. The mapping is kept, because it holds no personal data.
5. "Poista tallennetut päätökset" deletes the decisions after a confirmation, leaving the event unchecked.
6. "Tyhjennä" never deletes decisions: an accidental click must not lose unfinished work.
7. Deleting an event on the Vakioviitteet page deletes its links, decisions, mapping, used payments and collection cases. Deleting a link deletes only the link.
8. None of the steps above except deleting the event touches the event's collection cases.

### Used payments

After an event is checked its decisions are gone, and the date normally tells which payments were its own. It does not tell that when the treasurer linked or resolved a payment whose own event is another one, or that has no clear own event (no reference, or several). Without a trace, last year's late payment would be suggested again this year.

So `markChecked` stores a `UsedPayment` for each such payment: the payment id and the event id, no names. With "Sulje tarkistamatta" there is no run to tell the own events, so every linked or resolved payment is remembered. A payment that is also decided in another event is not remembered: it stays with that decision. Rejections are not remembered either.

In a later run these payments are left out, unless a decision takes them, and the notice `N maksua on jo käytetty tarkistetuissa tapahtumissa: ….` names the events.

### Collection cases

A result card forgets its people when the files are closed. Those the treasurer still expects money from are moved to Perintä, where each is a case ([perintätapaus](Glossary#perintätapaus)): `Debt` in [`domain/debts.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/debts.ts), with the event, the registrant id, the name, the e-mail, the missing amount, a note, the day it was made and the contacts ([yhteydenotto](Glossary#yhteydenotto)). The stage is not stored: without contacts a case is in "Ei yhteyttä", otherwise in "Odottaa maksua". The event's name, dates, reference and link are always read from the event.

**Moving.** "Siirrä perintään" on an unpaid or short row moves one person; "Siirrä kaikki perintään" and "Siirrä vajaasti maksaneet perintään" move the list. `newDebts` in [`taxman/debts.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/debts.ts) picks who can be moved:

- The amount is `missingCents`: expected minus paid. Without an expected amount there is no button, and the list's toast counts those left out.
- Whoever has a case already is skipped. The list also skips the ambiguous ones (below); their own button moves them, unless a case of the event already uses their registrant id (the database allows one case per event and id).
- `transferQuestion` asks first when someone on the list may have paid: no statement, no report, or open suggestions in the event. Nothing is moved from results that are older than the data; the page is drawn again instead.

**Linking a case to a registrant.** The registrant id is not stable. It changes when another column gets the e-mail role, and the ` #2` of a shared e-mail depends on the row order, so it can move to another person when a row is deleted. A case shown on the wrong person's row could make the treasurer collect from someone who has paid. So `linkDebts` works within one event and never guesses:

1. The same registrant id, and also the same name when the registrant has an e-mail. Without an e-mail the id is enough, because it comes from the response number or from the name itself.
2. Of what is left: the same e-mail and the same name, when exactly one case and one registrant have that pair.
3. If a case and a registrant with the same e-mail are still left, that registrant is `ambiguous`: the row says `Samalla sähköpostilla on avoin perintätapaus – tarkista Perinnästä.` So is a registrant without a case whose id another case uses.

Names are compared as [word sets](#names-and-tiers), so order and case do not matter. What happens when a name is corrected in the registration file after the move depends on the [registrant id](#column-mapping):

| The registrant has | After the correction |
|---|---|
| An e-mail | The row is ambiguous, although the case is the same person's: a needless "check this" is better than a case on the wrong row |
| No e-mail, but a response number | The case stays linked, whatever the name is |
| Neither | The id is made of the name, so it changes. The case counts as not found and the row offers "Siirrä perintään" again, as does the list's button. Moving the person would make a second case for the same payment, so the treasurer has to look in Perintä first |

Cases that fit nobody in the file are counted on the card (`N perintätapausta ei löydy ilmoittautumisista. Tarkista ne Perinnästä.`).

**On the card.** A linked row shows `debtNote` and a link to the case, `#/perinta/<id>`:

| Registrant | Text |
|---|---|
| Unpaid or short, the amount is what is missing | `Perinnässä · 15,00 € · viimeksi 12.1.2027` or `… · ei yhteyttä` |
| Unpaid or short, the amounts differ | `Perinnässä 15,00 € · puuttuu nyt 10,00 €`, with "Päivitä perinnän summa" |
| Any other status | `Perintätapaus on yhä auki.` |

The app never changes the amount or closes a case by itself: the treasurer may have lowered the amount after a cash payment. Because the list Maksettu is closed at first, the summary also has `N maksaneella on yhä avoin perintätapaus.`, and for the ambiguous ones who have paid `N maksaneella voi olla avoin perintätapaus. Tarkista Perinnästä.` The BCC lists and messages still include those who have a case. `leftOut`, the count in the "Merkitse tarkistetuksi" question and, when the event has ready results on the page, in the "Sulje tarkistamatta" question, includes the ambiguous ones.

**Closing.** "Merkitse maksetuksi" and "Luovu saatavasta" delete the case, its contacts and its note in one save, after a question. There is no undo. For an unchecked event whose registration file is open in Maksuvalvonta, the question has the tick box "Merkitse myös selvitetyksi Maksuvalvonnassa" (on for a waived case, off for a paid one), because otherwise someone who paid in cash would be unpaid again in the next run. `closeDebt` then adds a `resolveRegistrant` decision with a fixed note, `Maksettu (Perintä)` or `Luovuttu saatavasta`, never the case's own note. It follows the [lifecycle](#lifecycle) of decisions: the registrant id, usually the e-mail but the response number or the name when there is no e-mail, stays until the event is marked checked. The box is not shown when the registrant is already marked resolved (`canResolve`).

**Whom the mark is for.** The case's stored registrant id may belong to another person by now, so it is never used for the mark. `registrantOf` reads the event's open registration file and gives the registrant to whom `linkDebts` links the case; the decision gets that id. The box is not shown when the case is linked to nobody, when no file is open, or when its columns or prices are not in order: the person can then be marked resolved by hand. The payment files are not needed for this. If the file's rows change after the mark, the id can still move to another person with the same e-mail. So a resolved registrant whose e-mail another registrant of the event also has (`sharesEmail`) shows `Sama sähköposti on usealla – tarkista, että merkintä kuuluu hänelle.` in Selvitetyt, also when the mark was made by hand.

### What is stored where

| Data | Personal data? | Table in the database | In the transfer file? |
|---|---|---|---|
| Manual decisions: payment id, registrant id (e-mail, response number or normalised name), type, note | Yes | `decisions` | No |
| Collection cases: registrant id, name, e-mail, amount, note, day; contacts with date and way | Yes, until the case is closed or its event deleted, also after the event is checked | `debts`, `debt_contacts` | No |
| Used payments: payment id and event id | No names | `used_payments` | No |
| Per-event mappings: headers, roles, the price values that have an amount, and whether the prices are confirmed | No (only answer options that were given a price) | `mappings` | No |
| Mapping templates: name, headers and roles | No | `settings` | Yes |
| Message templates, event sales point, column names | No | `settings` | Yes |
| Vakioviitteet, events and links | Only names the user typed for them | `standard_refs`, `events`, `links` | Yes |

How the changes reach the database is on [Architecture](Architecture#data-and-storage). `parseState` in `store.ts` reads the decisions and mappings of the old version during the move: an unknown version gives an empty state, and malformed decisions or roles are dropped one by one.

Dropped files, registrant lists, payer names and results are never stored; of the registrants, only those the treasurer moves to Perintä are. Names, e-mails, messages, notes and mapping example values carry `.bk-private`, which [`print.css`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/styles/print.css) hides in print; nothing goes to the console.

## Copy outputs

[`messages.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/messages.ts) and [`ui/taxman/copy.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/taxman/copy.ts):

- **BCC line:** the unique, trimmed, lower-cased e-mails of the unpaid (or short) registrants, sorted, joined with `; `. Registrants without an e-mail are named under the button (`N maksamattomalla ei ole sähköpostia: …`), in a `.bk-private` span. Without a statement the unpaid BCC copy asks `… Kopioidaanko silti?` first.
- **Unregistered list:** tab-separated with the header `Nimi`, `Summa`, `Päivä`, `Kanava`, `Viesti`; amounts in clipboard form (`1234,50`).
- **Reminder and collection messages:** the templates from the settings (defaults in [`taxman/settings.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/settings.ts), Finnish and English), rendered as plain text with `renderPlainWith(template, values, MESSAGE_KEYS)` from [`template.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/template.ts). The keys are the payment instruction's plus `{nimi}`. At event level `{summa}` is the price or prices (`15,00 € / 20,00 €`) and `{nimi}` is empty; per person `{summa}` is the missing amount and `{nimi}` the display name. `{linkki}` is set only for a one-price event. In Perintä (`debtMessageValues`) `{nimi}` and `{summa}` are the case's, and `{linkki}` is set only when the case's amount is that one price, because the link would ask for the wrong amount. The reminder is preselected there until a reminder or a collection contact is recorded (`defaultMessage`): the default collection text claims that the person has been reminded. A line or `[ … ]` part whose placeholder is empty is left out, so `Hei[ {nimi}],` works for both. A missing payment link is not an issue in these templates (`findTemplateIssues(t, MESSAGE_KEYS, false)`).

## Future work

- **Kirjanpito's reference split could use `findReferences`.** Today Kirjanpito counts a payment for a reference only when its whole message is the reference, so "1834 Matti Meikäläinen" lands on "Myynti ilman viitettä". Changing that changes Kirjanpito's outputs (the reference split and the voucher lines), so it is a separate piece of work with its own spec and tests. It has to decide which references are "known" there (the vakioviitteet of the catalogue, or any reference with a valid check digit) and what to do with a payment that carries two references. When it is done, the result card's note about the difference (`Kirjanpidon viitejaossa …`) and the corresponding text in the guide are removed.
