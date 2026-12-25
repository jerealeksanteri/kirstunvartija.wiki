# Recognition rules

This page covers how the app decides what a file is, which statement rows are MobilePay payouts, how a payout reference is read, and how report rows and payment messages are classified. Every name and pattern mentioned is a setting; the values shown are the defaults ([Settings](Settings#defaults)).

The guiding rule from the design: **when the app does not recognise something, it shows it and does not guess.** A row that only looks like a MobilePay payout stays on the statement and is listed; an unknown row type is counted and flagged.

## File kind

[`detectKind`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/index.ts) looks only at the header. The file name is never used.

1. All ten statement columns present → an [OP](Glossary#op) statement ([tiliote](Glossary#tiliote)).
2. Otherwise, all report columns except `Viesti` present → a MobilePay report. `Viesti` is left out on purpose: a report downloaded without [Henkilökohtaiset tiedot](Glossary#henkilökohtaiset-tiedot) is still recognised, so the user gets the precise instruction instead of "unknown file".
3. Otherwise → unknown. The message names the missing columns of whichever kind matched more of its columns (the statement on a tie), counting `Viesti` for reports:

   `Tuntematon tiedosto. Odotettiin OP:n tiliotetta tai MobilePayn raporttia. Puuttuvat sarakkeet: <names>.`

   Kirjanpito's file list adds a link to the settings ("Tarkista sarakkeiden nimet asetuksista.") to this message only. `runBookkeeping` marks the file with `missingColumns` on its `FileStatus`, and the view looks at the mark, not at the words of the error, so the link does not depend on the language.

Then, per kind, the file is parsed. Any error makes the whole file unusable (shown as "Ei käytössä" in the file list) and the rest of the run continues without it.

| Situation | Message |
|---|---|
| Not CSV at all (reading throws) | `Tiedostoa ei voitu lukea CSV-tiedostona.` |
| A second statement in the same run | `Vain yksi tiliote kerrallaan – poista toinen.` (the first statement is used) |
| Statement: unreadable date | `Tiliotteen sarakkeen "Kirjauspäivä" arvoa "<value>" ei voi lukea päivämääräksi (rivi <n>).` |
| Statement: unreadable amount | `Tiliotteen sarakkeen "Määrä EUROA" arvoa "<value>" ei voi lukea summaksi (rivi <n>).` |
| Report without `Viesti` | `Raportista puuttuu Viesti-sarake, joten maksuja ei voi jakaa vakioviitteille. Lataa raportti uudelleen MobilePayn portaalista ja valitse latauksessa Henkilökohtaiset tiedot.` |
| Report: unreadable `Summa` or `Saldo` | `Raportin sarakkeen "<column>" arvoa "<value>" ei voi lukea summaksi (rivi <n>).` |
| Report: unreadable `Kirjauspäivä` | `Raportin sarakkeen "Kirjauspäivä" arvoa "<value>" ei voi lukea päivämääräksi (rivi <n>).` |

`<n>` is the physical line where the record starts (the header is line 1). The parsers also have `Tiliotteesta puuttuu sarake: …` and `Raportista puuttuu sarake: …` for a missing column; in a normal run they cannot trigger, because detection already requires those columns, but they keep the parsers safe on their own.

The view detects the kind as soon as a file is read, so that a second statement asks `Korvataanko tiliote <old> tiedostolla <new>?` before it replaces the first (cancelling drops the new file). The "Vain yksi tiliote kerrallaan" status is therefore a safeguard in the domain rather than something the user normally sees. Dropping a file with the same name as one already in the list replaces it.

## MobilePay rows on the statement

[`parseStatement`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/statement.ts) gives each row one of three kinds:

| Kind | Condition | What happens |
|---|---|---|
| `mobilepay` | The reference matches the settlement reference pattern **and** the explanation equals the setting **and** the payer starts with one of the payer names | Removed from the cleaned statement and reconciled |
| `suspect` | The reference matches the pattern, but the explanation or the payer does not | Stays on the statement; listed as a warning |
| `other` | The reference does not match the pattern | Stays on the statement silently |

Details:

- **Reference:** the `Viite` cell with all whitespace removed is tested against the pattern (see [below](#settlement-reference)).
- **Explanation (`Selitys`):** trimmed and compared case-insensitively with `VIITESIIRTO`.
- **Payer (`Saaja/Maksaja`):** both the cell and each configured name are normalised: upper-case, runs of whitespace collapsed to one space, trimmed, trailing `,`, `.` and `;` removed. The row's payer must **start with** a configured name. So `VIPPS MOBILEPAY AS,` matches `VIPPS MOBILEPAY AS`, and the shorter `VIPPS` also catches `VIPPS AS` or a future `VIPPS MOBILEPAY OY`. One match is enough.
- **The amount's sign is not checked.** The reference pattern is what keeps outgoing payments out: a payment to Vipps MobilePay for a [saldon korotus](Glossary#saldon-korotus) invoice carries an invoice reference, not a payout reference, so it is `other` and stays on the statement. There is a test for exactly this (`keeps an outgoing payment to Vipps MobilePay`).
- **A name alone is never enough.** Only the reference makes a row a candidate; the name and explanation then decide between `mobilepay` and `suspect`.

A suspect row is shown in the summary under "Tarkista ennen kirjausta:" as `N tiliotteen riviä muistuttaa MobilePay-tilitystä, mutta maksaja ei ole MobilePay. Se jää tiliotteelle: <date> <amount>; …` and, in the results, under "Tunnistamattomat rivit" as `Näyttää MobilePay-tilitykseltä, mutta maksaja on <payer>. Jos MobilePay on vaihtanut nimeään, lisää nimi asetuksiin.` (the payer's name is hidden from print). Suspect rows never block downloads: they are not removed, so they need no voucher line.

## Settlement reference

The [tilitysviite](Glossary#tilitysviite) ties a statement row to its settlement ([tilitys](Glossary#tilitys)) in the report. The default pattern is:

```
^0?2(?<myyntipaikka>\d{8})001(?<paiva>\d{6})\d$
```

| Part | Meaning |
|---|---|
| `^0?2` | MobilePay's `02` prefix; the statement drops the leading zero, so it is optional |
| `(?<myyntipaikka>\d{8})` | The sales point's short number, zero-padded to 8 digits. **Required group.** |
| `001` | Fixed |
| `(?<paiva>\d{6})` | The payout date as `DDMMYY`. Optional group. |
| `\d$` | The check digit (not validated) |

Rules in [`bookkeeping/settings.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/settings.ts):

- The pattern is a JavaScript `RegExp` without flags, tested against the reference **with all whitespace removed**, regardless of the comparison settings below.
- The `myyntipaikka` group, with leading zeros removed (`00012345` → `12345`), is the sales point ([myyntipaikka](Glossary#myyntipaikka)) the messages name.
- The `paiva` group, read as `DD.MM.20YY`, is the settlement date the messages name. If the group is missing or not a real date, the OP booking date is used instead.
- An invalid stored pattern never throws: it simply matches nothing.

The reference is not used to find the settlement by sales point and date. It is compared as a whole: the statement's `Viite` and the report's `Tilaustunnus/Viite` (on the payout row) are both turned into a comparison key:

1. trim;
2. if "Poista välilyönnit" (ignore spaces) is on, remove all whitespace;
3. if "Poista etunollat" (ignore leading zeros) is on, remove leading zeros.

With the defaults (both on), the report's `02000123450010110269` and the statement's grouped form of the same number give the same key. Turning either option off breaks matching for the default formats; they exist in case MobilePay or OP change how the number is written.

If the merchant changes the reference format in the MobilePay portal, the pattern must be changed to match, keeping the `myyntipaikka` group (and `paiva` if the date is still in it).

## Report rows

[`parseReport`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/report.ts) reads only these columns into a `ReportRow`: `Myyntipaikka`, `MSN/MobilePay-lyhytnumero`, `Kirjauspäivä`, `Tyyppi`, `Summa`, `Saldo`, `Viesti`, `Tilaustunnus/Viite` and `Suunniteltu maksupäivä`. Cells are trimmed. The customer name and phone columns, `Palkkio` and `Nettosumma` are never read.

- **Sales point:** the [lyhytnumero](Glossary#lyhytnumero) without leading zeros. Vipps MobilePay [renames its column](File-Formats#the-short-number-column-from-12-january-2027) on 12 January 2027. When the setting has either name, `reportColumnNames` in `settings.ts` accepts both names of that language; any other name in the setting is the only one accepted. A missing column is listed by the name in the setting.
- **Row type:** `Tyyppi`, trimmed and lower-cased, is looked up among the seven configured names (also lower-cased). A match gives `sale`, `refund`, `fees`, `payout`, `topUp`, `creditNote` or `correction`; anything else is `unknown`, and the raw name is kept for messages and voucher lines. A report with rows but no `payout` row, and with named types that are not in the settings, gets a note ([below](#a-report-without-a-known-settlement)). Two settings may not share a name (validation refuses it), because the later one would win.
- **De-duplication key:** every raw field of the record **except** the columns named `Asiakkaan nimi` and `Asiakkaan puhelinnumero`, or `Customer name` and `Customer phone number` in a report in English, and `Maksuratkaisu` (`Payment solution`), whose values are renamed on 12 January 2027. The fields are joined with a unit separator. These names are fixed in the code, not settings. Two rows with the same key are the same row (see [joining files](Settlements-and-Reconciliation#joining-files)).
- **Source:** the index of the report among the run's successfully parsed reports, and the record's byte range, for the [voucher attachment](Byte-Exact-Outputs#voucher-attachment).

### A report without a known settlement

When a report is read with row type names that do not match the settings, for example an English report with the Finnish names, none of its settlements is found: every payout on the statement becomes `missing`, and the blocking message asks for a report the user already has. `runBookkeeping` therefore sets `typesNote` on the report's `FileStatus` when it has no `payout` row and at least one unknown type with a name. The file list shows it below the file, with the link "Tarkista rivityypit asetuksista.":

`Raportista ei löytynyt tilityksiä. Asetuksista puuttuu rivityyppi: <types>. Jos raportti on englanniksi tai MobilePay on nimennyt rivityypin uudelleen, kirjoita nimet kohtaan Asetukset → Kirjanpito → Rivityypit.`

The file stays usable ("Luettu"), and the note changes no sum, match or gate reason. A report whose types are all known gets no note: nothing in it has been settled yet.

## Sales point names

A sales point is identified by its short number everywhere. Its display name is, in order:

1. the label of Maksulinkit's sales point with the same number (leading zeros ignored);
2. the report's `Myyntipaikka` (from the first row of that sales point seen in the run).

In blocking messages the sales point is written as `Name (12345)` when a name is known and differs from the number, otherwise just `12345`. Names may come from the report even when its ledger failed.

## Vakioviite in a payment's message

A sale ([Toteutunut](Glossary#toteutunut) row) counts as paid with a [vakioviite](Glossary#vakioviite) when its whole `Viesti`, with all whitespace removed, is a valid Finnish reference number: 4–20 digits whose last digit is the 7-3-1 check digit of the others (`isReference` in [`reference.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/reference.ts), the same check Maksulinkit uses). So `1834` and `18 34` count; `Viite 1834`, `1834 pikkujoulut` and `1835` (wrong check digit) do not, and fall under "Myynti ilman viitettä". Maksulinkit puts the bare reference in the payment link's comment and can lock it, which is why this strict rule works for payments made through its links.

How the split is used is on [Settlements and reconciliation](Settlements-and-Reconciliation#reference-split).

## Maksuvalvonta's rules compared

Maksuvalvonta reuses the file detection and parsers above, so a file is recognised (or rejected) the same way in both tools. Its own rules differ in three places; the details are on [Payment tracking](Payment-Tracking):

- **A reference may be surrounded by text.** `findReferences` finds a known reference inside a longer message (`1834 Matti Meikäläinen`, `Pikkujoulut 18 34`), and also in an OP transfer's `Viite` and `Viesti`. In exchange, only the references of saved links count, never an arbitrary number with a valid check digit. A message with two known references belongs to no single event.
- **Which statement rows are payments.** Only incoming rows of kind `other`: the payout and suspect rows above are left out.
- **Which report rows are payments.** Only the sale and refund types; fees, payouts and the other known types are skipped, and unknown types are counted but not matched.

So for the same reference Maksuvalvonta can count more MobilePay sales than Kirjanpito's reference split does; the difference is in the bookkeeping's "Myynti ilman viitettä" line. Using the looser rule in Kirjanpito too is listed as [future work](Payment-Tracking#future-work).
