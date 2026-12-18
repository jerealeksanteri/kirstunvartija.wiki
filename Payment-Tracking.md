# Payment tracking

The Taxman is the app's third tool, at `#/perinta`. The treasurer ([rahastonhoitaja](Glossary#rahastonhoitaja)) selects events whose due date has passed, drops the MobilePay report, optionally the [OP](Glossary#op) statement ([tiliote](Glossary#tiliote)), and one MS Forms registration export per event. The tool matches every registration ([ilmoittautuminen](Glossary#ilmoittautuminen)) to the payments and says who has paid, who has not, and which payments need a person to decide.

The design spec is [`2026-12-17-the-taxman-design.md`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/docs/superpowers/specs/2026-12-17-the-taxman-design.md) (Finnish). This page describes the rules as built, including the refinements made during implementation.

The guiding rule: **a wrong "paid" is the worst failure.** A wrong "unpaid" is noticed when the person replies to the reminder; a wrong "paid" silently loses the money. So only certain pairs are assigned automatically, and everything else is a suggestion or a list.

Code: [`src/domain/taxman/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/src/domain/taxman) (pure functions, tested) and [`src/ui/taxman/`](https://github.com/jerealeksanteri/mobilepay-helper/tree/main/src/ui/taxman) (rendering only). Bookkeeper's Helper is not changed: The Taxman reuses its CSV reader, file detection and parsers, and reads its extra columns from the same records.

## Data flow

```mermaid
flowchart LR
  links["Saved links"] --> events["groupEvents"]
  events --> sel["Selected events"]
  pay["OP and MobilePay CSV (bytes)"] --> read["readPaymentFiles"]
  reg["Forms XLSX or CSV (bytes)"] --> table["readRegistrationTable"]
  table --> map["suggestMapping / stored mapping"]
  map --> regs["buildRegistrants"]
  sel --> run["runTaxman"]
  read --> run
  regs --> run
  state["Decisions (mph-taxman-v1)"] --> run
  run --> match["matchEvents"]
  match --> res["TaxmanRun: files, notices, one EventResult per event"]
```

1. [`ui/taxman/view.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/ui/taxman/view.ts) groups the saved links into events ([`events.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/events.ts)) and shows the selection and the download range.
2. Payment files go into one shared drop zone; each selected event has its own registration drop target, so a file never has to be guessed to an event. The pickers offer `.csv` and `.xlsx`/`.csv`, but every dropped or picked file is passed to the readers, so a wrong file shows its message (`Tuntematon tiedosto. …` in the file list, or the unreadable-registration message) instead of vanishing. A registration file is read once, when it is dropped, and its mapping is taken from storage or suggested.
3. On every change the view calls `runTaxman` in [`index.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/index.ts) with the selected events, the payment files, the registration tables and mappings, all saved links, the stored decisions, the settings and today's date. Nothing is cached between runs. When the payment files contained identical rows, the file list says `N päällekkäistä riviä ohitettu.` (`TaxmanRun.duplicates`).
4. `runTaxman` reads the payment files, builds each event's registrants, calls `matchEvents` in [`match.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/match.ts) and collects the run-level notices.

```ts
interface TaxmanRun {
  range: { from: string; to: string };               // the download range
  files: PaymentFileStatus[];                        // kind, ok, rows, date range, error, coverage note
  duplicates: number;                                // payment rows dropped as duplicates (not shown in the UI)
  notices: string[];                                 // missing OP / MobilePay, unknown row types, unselected events
  match: MatchResult | null;                         // null without a usable payment file or selected event
}
```

Without any usable payment file the run stops with `Lisää MobilePayn raportti tai OP:n tiliote.` An event without a registration file (`Lisää tapahtuman ilmoittautumiset.`), with an unreadable one, or with a mapping that is not ready (`Valitse sarakkeille roolit, niin maksut tarkistetaan.`) is "not ready": it gets a card with the reason, its payments are listed as paid without registering, and it takes part in nothing else.

Like Bookkeeper's Helper, file contents, registrants and results live only in the view's closure. [`main.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/main.ts) calls `taxmanView.close()` on every route change except to The Taxman itself and to the user guide. "Tyhjennä" drops the files but keeps the selection and the decisions.

## Events from saved links

An event is a [vakioviite](Glossary#vakioviite). `groupEvents(links, today)` groups the saved links by their normalised reference (digits only, leading zeros dropped):

| Event field | Source |
|---|---|
| `reference` | The normalised reference |
| `name` | The most common link name; ties go to the newest link (`savedAt`, then the later link in the list); `Viite <ref>` when all are blank |
| `pricesCents` | The distinct link amounts in cents, ascending |
| `start` | The earliest non-empty link `start` |
| `due` | The latest link `due` |
| `salesPoints` | The distinct link sales point numbers |
| `linkUrl` | The newest link's URL, only when the event has one price (for `{linkki}`) |
| `status` | `checked` only when every link is `checked` |
| `warnings` | `Saman viitteen linkeillä on eri tapahtumanimiä: …` and `Saman viitteen linkeillä on eri eräpäiviä – käytetään myöhäisintä.` |

An unchecked event is selectable only when it has a due date before today; otherwise its `blockedReason` is `Ei eräpäivää – lisää eräpäivä Link Generatorissa.` or `Eräpäivä ei ole vielä mennyt.` Links without a reference are listed separately with `Ei vakioviitettä – ei voi tarkistaa.` Events are sorted by due date (none last), then by reference (shorter first, then lexically).

The saved link model ([`domain/saved-link.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/saved-link.ts)) gained `id`, `start` and `status` for this:

- `start` is the date the payment instruction was sent; empty in the form means the save date. It may not be after `due` (`Aloituspäivä ei voi olla eräpäivän jälkeen.`).
- Re-saving the same link (`isSameLink`: same URL, event and due date) keeps its `id` and `status` and updates `start`.
- Old links are migrated on load: a new `id`, `start` from `savedAt` (capped at `due`), or `due` without `savedAt`, and `status: 'unchecked'`; the list is written back at once so the ids stay stable.
- Marking an event checked sets every link of the reference to `checked`; "Avaa uudelleen" sets them back to `unchecked`. The status is only changed in The Taxman; the Link Generator shows it read-only.

**Download range** (`downloadRange`): from the earliest `start` of the selected events (today if none) to today. The instructions list the event sales point from the settings and every other [myyntipaikka](Glossary#myyntipaikka) used by the selected events' links. Today is the end because the MobilePay report only has completed payments and OP often books an incoming transfer on the next banking day; the view says so.

## Reading the payment files

[`payments.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/payments.ts) turns the OP and MobilePay files into one list of `TaxPayment`:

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

Each file is read with Bookkeeper's Helper's `readCsv`, `detectKind`, `parseStatement` and `parseReport`, so a broken file gets exactly the same message as there ([Recognition rules](Recognition-Rules#file-kind)) and only that file is skipped. Both parsers return one row per `table.records` entry in the same order, which a test pins, so the extra columns are read from the same record by index.

- **OP:** only incoming rows (`amountCents > 0`) of kind `other` are payments: MobilePay payouts and the rows that only look like payouts are left out by the existing recognition rules. `Saaja/Maksaja`, `Viesti` and `Arkistointitunnus` are read in addition (their names are already OP column settings). Unlike Bookkeeper's Helper, several statements are allowed, because ranges may overlap.
- **MobilePay:** `Toteutunut` rows ([Toteutunut](Glossary#toteutunut)) are payments and `Hyvitys` rows are refunds ([hyvitys](Glossary#hyvitys)); the type names come from the bookkeeping settings. Every other known type (fees, payouts, top-ups, credit notes, corrections) is skipped; unknown types are counted for the notice `Raportissa on N riviä tuntematonta tyyppiä, joita ei tarkistettu.` The customer name and the PSP reference are read from columns named in The Taxman's settings (defaults `Asiakkaan nimi` and `PSP-viite`), not from `mpColumns`: adding them there would make `detectKind` call a report without them unknown in Bookkeeper's Helper too. If either is missing: `Raportista puuttuu sarake <nimi>, jota The Taxman tarvitsee. Lataa raportti uudelleen ja valitse latauksessa Henkilökohtaiset tiedot.` Both columns only exist in a report downloaded with [Henkilökohtaiset tiedot](Glossary#henkilökohtaiset-tiedot).
- **Coverage note:** when a file's rows start more than 7 days after the download range starts or end more than 7 days before today: `Tiedoston rivit kattavat vain ajan … – tarkista, että latasit koko aikavälin.` It is a note, not an error, because quiet weeks have no rows.
- **Notices:** `Tilisiirtoja ei tarkistettu, koska OP:n tiliotetta ei ole lisätty. …` without a statement, `MobilePay-maksuja ei tarkistettu, …` without a report.

### Payment ids and duplicates

| Source | Id |
|---|---|
| OP row with an archive id | `op:<Arkistointitunnus>` |
| OP row without one | `op#<fnv1a of booking date, amount, reference, message and payer>` |
| MobilePay sale with a PSP reference | `mp:sale:<PSP-viite>` |
| MobilePay refund with a PSP reference | `mp:refund:<PSP-viite>` |
| MobilePay row without one | `mp#<fnv1a of Bookkeeper's Helper's ReportRow.key>` (every field except the name and phone) |

The row type is part of the MobilePay id because the Vipps MobilePay documentation says a refund has its own PSP reference but does not say it never equals a capture's. Rows with the same id are the same payment: overlapping reports and statements are counted once. Decisions refer to these ids, so they survive a run with a different date range. `fnv1a` is in [`hash.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/hash.ts).

## Registration files and the XLSX reader

[`registrations.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/registrations.ts) reads a registration file into a `Sheet` (`{ header, rows }`, all strings):

- a zip file (`PK\x03\x04`) is read as XLSX;
- a non-zip file named `.csv` is read with `readCsv`;
- any other non-zip file is refused: an old binary `.xls`, a renamed `.xlsx` that is not one, a PDF or anything else;
- a header with no names, or any exception, gives `Ilmoittautumistiedostoa ei voitu lukea. Tallenna se Excel-muodossa (.xlsx) tai CSV:nä.`

Duplicate header names get a suffix (`Nimi`, `Nimi (2)`), and blank rows are dropped.

[`xlsx.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/xlsx.ts) is a small synchronous reader on top of fflate's `unzipSync` (pinned at 0.8.3). It has no DOM: `DOMParser` is not available in the node tests, and the domain does not use the DOM, so XML is read with a few regular-expression scanners.

- **The first sheet:** the first `<sheet>` in `xl/workbook.xml`, its `r:id` resolved through `xl/_rels/workbook.xml.rels` (so a sheet file not called `sheet1.xml` works).
- **Cells:** shared strings (`t="s"`, from `xl/sharedStrings.xml`), inline strings (`inlineStr`), formula strings (`str`), booleans (`b`, as `TRUE`/`FALSE`) and numbers (as written). Rich text runs (`<r><t>`) are concatenated and phonetic runs (`<rPh>`) skipped. XML entities, numeric ones included, and Excel's `_xHHHH_` escapes are decoded.
- **Positions:** a cell's column comes from its `r` reference (`C5`), so empty cells that Excel leaves out land in the right column; rows are padded to the header's width.
- **No date conversion:** Forms' start and completion times stay serial numbers. They are not needed for matching, and the mapping suggests ignoring them.

The internal `XlsxError` messages never reach the user; any failure becomes the message above.

## Column mapping

The mapping (`FormMapping` in [`mapping.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/mapping.ts)) gives each header a role and, for price columns, each distinct value an amount in cents.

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

**Price safety:** an answer without an amount, the blank answer included, never becomes 0 €. Its registrants get `expectedCents: null` (status `unchecked`, "Summa tarkistamatta") and the warning `Hintaluokalle "…" ei ole annettu summaa.`, where a blank answer is shown as `(tyhjä)`. 0 € only comes from an amount the treasurer typed.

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

- The event's mapping is stored under its reference in `mph-taxman-v1` as soon as the user changes it. Of the price values, `setMapping` keeps only those with an amount (a typed 0 € included), never every distinct answer; `pricesConfirmed` and `suggested` (only values that have an amount) are stored with them. The next time a file is dropped for that event the stored mapping is used, completed by `completeMapping`: headers the stored mapping has no role for get the suggested role (and, for a price column, the suggested prices); stored roles and prices stay.
- "Tallenna pohjaksi" saves a `MappingTemplate` to the settings: a name and the non-ignored roles by header, never prices or values (`templateFrom`). Saving a template with an existing name replaces it.
- For an event without a stored mapping, the template whose headers are all in the file and that has the most headers is applied (the first one on a tie): `Käytetään pohjaa "…".` Its prices are suggested afresh from the event's prices.

## Matching

[`match.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/match.ts) decides which registrant each payment belongs to. One payment goes to at most one registrant; a registrant can have several payments, which are added up.

### Which payments take part

- MobilePay payments only from the event sales point (a setting) and from the sales points of the selected events' links.
- OP payments as read above.
- Payments taken by a manual decision are out of the automatic processing entirely (see [order](#processing-order)).

### References in free text

`findReferences(text, known)` in [`references.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/references.ts) finds known references in a payment's texts (MobilePay `Viesti`; OP `Viite` and `Viesti`, joined):

1. Runs of digit groups separated by single spaces or no-break spaces (`\d+(?:[  ]\d+)*`).
2. Every contiguous sub-sequence of groups in a run is joined and stripped of leading zeros, and kept if it is a known reference. So `18 34` and `1834 2026` find `1834`, but a longer number such as `9918340` does not.
3. Known references are those of **all** saved links, selected or not. An arbitrary number with a valid check digit is never accepted, so a phone number or an amount does not look like a reference.
4. Letters may touch the digits (`1834Matti`).

This is deliberately looser than Bookkeeper's Helper, which counts a payment for a reference only when its whole message is a valid reference ([Recognition rules](Recognition-Rules#vakioviite-in-a-payments-message)). The result card says so in a note, because the Taxman's received amount for a reference can be higher than the bookkeeping's reference split for it.

How many references were found decides the path:

| Found | Path |
|---|---|
| none | Stage 2 (payments without a reference) |
| only references of unselected events | Skipped; MobilePay ones are counted for `N maksua kuuluu tapahtumiin, joita ei valittu.` |
| two or more, at least one selected | Listed in every selected named event's unregistered (❓) list, never assigned automatically, and **not counted in any event's received total** (so the same money is never counted twice); the UI adds `Maksussa on useamman tapahtuman viite.` |
| exactly one, selected | Stage 1 in that event, or [cross-assignment](#cross-assignment) |

### Names and tiers

[`names.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/names.ts) turns a name into a set of words: lower-cased, accents removed (`NFD`, combining marks dropped, so ä → a and é → e), split on anything that is not `a`–`z` (punctuation, digits and hyphens split: Anna-Liisa → anna, liisa), de-duplicated and sorted. Word order, case and extra words in the payer's name do not matter, because the registrant's words must be found in the payer's words, not the other way round.

A payment has two payer sources: the payer's name and the words of its message (references and digits drop out). A registrant's name sources are compared with both, its payer source only with the payer's name; the best tier wins.

| Tier | Condition (registrant words R, payer words P) |
|---|---|
| certain | R has at least two words and every one is in P |
| likely | R has at least two words; all but one are in P, and that one is close to a P word not already used: one edit apart (both at least 4 letters) or a prefix of it, either way (the shorter at least 3 letters, Jere ~ Jeremias) |
| weak | At least one R word of 3 or more letters is in P |
| none | Otherwise |

A one-word name can never be certain: one word matches too many people. The app does not know which word is the surname, so "only the surname matches" becomes "part of the name matches" (weak).

### Processing order

`matchEvents` runs in three steps:

1. **Decisions** (manual) are applied first, over all events sorted by reference (shorter first, then lexically, as the event list: `compareRefs`). An `assign` locks the payment to the registrant (the first one wins, so when one payment is assigned in two events the smaller reference wins, whatever the UI order); a `reject` removes the pair and marks the payment as rejected in that event; a `resolveRegistrant` adds a note; then each `resolvePayment` moves a still free payment to the event's resolved list. Decisions override everything else: sales point, date window and references. Decisions naming a payment or registrant that is not in this run are ignored.

   **Conflicts (R12):** `addDecision` keeps a payment's `assign`/`resolvePayment` in one event only, but stored state can still hold one payment decided under two references. `MatchResult.conflicts` lists every payment of this run that has an `assign` or `resolvePayment` under two or more references of the input decisions (selected or not), with the references (sorted by `compareRefs`) and the `winner`: the reference whose decision was applied (assignments before resolutions, then the smaller reference). A payment whose decisions were applied nowhere (for example only unselected events) is not listed. Sorted by payment id. The UI shows `Sama maksu on päätetty useammassa tapahtumassa (…). Se lasketaan tapahtumaan …. Poista ylimääräinen päätös.` above the cards (an event that is not selected is named `viite <ref>`), with the payment's payer, amount, date and channel and a "Poista ylimääräinen päätös" button that removes the other references' decisions of that payment after a confirmation (`Poistetaanko maksun päätös tapahtumista …? Maksu lasketaan sen jälkeen vain tapahtumaan ….`, plus `Tapahtumaa <viite> ei ole valittu, joten et näe sen päätöstä nyt.` for each losing event that is not selected, since its decision could win if it were); "Kumoa" in the winning event moves it to the other event instead.
2. **Stage 1:** payments with exactly one selected reference, per event.
3. **Stage 2:** payments without a known reference, against the registrants not yet covered.

### Assignment within an event

The candidates of an event are its stage 1 payments (and cross-assigned ones). For each candidate every registrant gets a tier; a rejected pair scores `none`.

1. **Order:** payments by their best tier (certain first), then by date and id, so the surest pairs are locked first.
2. **Pool:** the registrants at the payment's best tier, minus those already covered (locked payments ≥ expected amount, or any payment when the expected amount is unknown). If all are covered, they all stay in the pool.
3. **Pick:** with one registrant in the pool, that one. With several, the one whose remaining amount equals the payment, if exactly one does. Otherwise no pick: a suggestion listing the whole pool, `Kaksi yhtä hyvää vaihtoehtoa.`
4. **Automatic assignment** happens only when **all** of these hold:
   - the tier is certain;
   - the pool had exactly one registrant before the amount rule (a tie broken only by the amount is a suggestion with the one picked registrant);
   - the payment carries this event's own reference (not cross-assigned);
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

Cross-assignment ([ristikohdistus](Glossary#ristikohdistus)) handles a payment made with the wrong event's reference. If a payment carries the reference of selected event X, X is ready, the payer's best tier among X's registrants is below likely, and in other selected, ready events Y it is at least likely, the payment becomes a candidate in every such Y (not in X) with the reason `Maksussa on tapahtuman X viite.` It is never automatic there. When a suggestion in Y is rejected, the pair scores `none`; once no Y is left at likely, the payment goes back to X: to X's unregistered list, or a weak suggestion there.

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
- **received:** the payments locked to registrants (automatic and decided) plus the unregistered payments that carry **this event's reference and no other**. Not included: open suggestions, payments with several references, resolved payments and rejected ones. The guide says so, because the treasurer compares this number with the event's project in [Kitsas](Glossary#kitsas).
- **channels:** received split into MobilePay with this event's reference, MobilePay without it (no reference, or another event's reference after a cross-assignment was accepted) and transfers, each with a count;
- **beside received:** `multiRef`, the payments in this event's unregistered list that carry several known references (those R11 keeps out of received), and `resolved`, this event's resolved payments, each with a count and a sum. The summary shows them under "Saatu" when not zero: `Lisäksi usean tapahtuman viitteellä: N kpl, X €` and `Lisäksi selvitetyiksi merkittyjä maksuja: N kpl, X €`, each with a copy button;
- **counts:** paid, suggestions, unpaid, unregistered, deviations (`short`, `double`, `multiple`, `over`, `unchecked`) and `resolvedRegistrants` (registrants marked resolved, shown as `Selvitetyksi merkittyjä ilmoittautuneita N (ei mukana odotetussa summassa).`).

`EventResult.rejected` lists the payments with a reject in the event that are in none of this event's lists, not taken by a decision and not in the run-level unmatched list (for example a payment suggested in another event, or one that a rejected cross-assignment sent back to its own event), so that their "Kumoa" stays reachable on this card.

### Determinism

The same input in any file order gives the same result:

- payments are sorted by date, then amount, then id, both after reading and before matching;
- registrants by row, then id; events by due date, then reference; decisions are applied in reference order;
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

Decisions are stored per event reference. `addDecision` in [`store.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/store.ts) keeps them consistent:

- `assign` removes every other `assign` and `resolvePayment` of the same payment (in all events) and the `reject` of the same pair in this event;
- `reject` removes the `assign` or `reject` of the same pair in this event;
- `resolvePayment` removes every `assign` and `resolvePayment` of the same payment;
- `resolveRegistrant` replaces the registrant's earlier note in this event.

An automatically assigned payment can be corrected with "Ei kuulu tälle" next to it in the registrant's payments (Maksettu and Summapoikkeamat). It stores a `reject` of that pair, so by the rule above the payment is no longer automatic: it becomes a suggestion for another registrant or goes to the unregistered list or "Hylätyt ehdotukset", where "Kumoa" on "Hylätty ehdotus" brings the automatic assignment back.

"Kumoa" removes one decision (`removeDecision`); on a rejected payment it removes all of its rejects in the event at once. Each decision is stored at once and the run is recalculated.

"Liitä ilmoittautuneeseen…" on a payment in an event's unregistered (❓) list or in the run-level unmatched list offers the registrants of every ready event, grouped by event; the `assign` is stored under the chosen registrant's event. A resolved registrant (`resolveRegistrant`) is no longer a stage 2 candidate, so payments without a reference are not suggested to them; stage 1 still treats them as candidates.

### Lifecycle

1. A decision is stored as soon as it is made, so an interrupted check can continue later with the same files.
2. "Merkitse tarkistetuksi" asks for confirmation (`Merkitäänkö … tarkistetuksi? Tapahtuman tallennetut päätökset (N kpl) poistetaan.`), then sets every link of the reference to `checked` and deletes **all** decisions of the reference, so personal data does not stay and a later event reusing the reference cannot inherit them.
3. "Poista tallennetut päätökset" deletes them after a confirmation, leaving the event unchecked.
4. "Tyhjennä" never deletes decisions: an accidental click must not lose unfinished work.
5. When The Taxman opens, `pruneState` drops the decisions and mappings of references that no saved link has any more.
6. Reopening a checked event starts without decisions. The mapping is kept, because it holds no personal data.

### What is stored where

| Data | Personal data? | Where | In the settings file? |
|---|---|---|---|
| Manual decisions: payment id, registrant id (e-mail, response number or normalised name), type, note | Yes | `localStorage` `mph-taxman-v1` | No |
| Per-event mappings: headers, roles, the price values that have an amount, and whether the prices are confirmed | No (only answer options that were given a price) | `mph-taxman-v1` | No |
| Mapping templates: name, headers and roles | No | Settings (`mph-settings-v1`) | Yes |
| Message templates, event sales point, column names | No | Settings | Yes |
| Links' `id`, `start`, `status` | No | Saved links (`mph-saved-links-v1`) | No (links are never exported) |

`mph-taxman-v1` holds `{ version: 1, decisions: { <ref>: Decision[] }, mappings: { <ref>: FormMapping } }`. `parseState` is tolerant: an unknown version gives an empty state, and malformed decisions or roles are dropped one by one. Access goes through `loadTaxmanState`/`storeTaxmanState` in [`services/storage.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/services/storage.ts); `writeJson` returns `false` when `localStorage` is missing or throws, `storeTaxmanState` passes that on, and the UI then says `Päätöstä ei voitu tallentaa selaimeen.` or `Mäppäystä ei voitu tallentaa selaimeen.` and the in-memory state keeps working. The browser and the desktop app have separate storage, as for saved links.

Dropped files, registrant lists, payer names and results are never stored. Names, e-mails, messages, notes and mapping example values carry `.bk-private`, which [`print.css`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/styles/print.css) hides in print; nothing goes to the console.

## Copy outputs

[`messages.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/messages.ts) and [`ui/taxman/copy.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/ui/taxman/copy.ts):

- **BCC line:** the unique, trimmed, lower-cased e-mails of the unpaid (or short) registrants, sorted, joined with `; `. Registrants without an e-mail are named under the button (`N maksamattomalla ei ole sähköpostia: …`), in a `.bk-private` span. Without a statement the unpaid BCC copy asks `… Kopioidaanko silti?` first.
- **Unregistered list:** tab-separated with the header `Nimi`, `Summa`, `Päivä`, `Kanava`, `Viesti`; amounts in clipboard form (`1234,50`).
- **Reminder and collection messages:** the templates from the settings (defaults in [`taxman/settings.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/taxman/settings.ts), Finnish and English), rendered as plain text with `renderPlainWith(template, values, MESSAGE_KEYS)` from [`template.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/template.ts). The keys are the payment instruction's plus `{nimi}`. At event level `{summa}` is the price or prices (`15,00 € / 20,00 €`) and `{nimi}` is empty; per person `{summa}` is the missing amount and `{nimi}` the display name. `{linkki}` is set only for a one-price event. A line or `[ … ]` part whose placeholder is empty is left out, so `Hei[ {nimi}],` works for both. A missing payment link is not an issue in these templates (`findTemplateIssues(t, MESSAGE_KEYS, false)`).

## Future work

- **Bookkeeper's Helper's reference split could use `findReferences`.** Today Bookkeeper's Helper counts a payment for a reference only when its whole message is the reference, so "1834 Matti Meikäläinen" lands on "Myynti ilman viitettä". Changing that changes Bookkeeper's Helper's outputs (the reference split and the voucher lines), so it is a separate piece of work with its own spec and tests. It has to decide which references are "known" there (the saved links' references, or any reference with a valid check digit) and what to do with a payment that carries two references. When it is done, the result card's note about the difference (`Kirjanpidon viitejaossa …`) and the corresponding text in the guide are removed.
