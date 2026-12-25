# Settings

Settings are entered on first launch and edited at `#/asetukset`. They hold the association's details, the sales points, the accent colour, the payment instruction template, the bookkeeping rules and Maksuvalvonta's settings. This page concentrates on the bookkeeping part, which Kirjanpito depends on, and Maksuvalvonta's part.

Code: [`domain/settings.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/settings.ts) (the whole model, the transfer file), [`domain/bookkeeping/settings.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/settings.ts) (bookkeeping defaults, validation, parsing), [`domain/taxman/settings.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/taxman/settings.ts) (Maksuvalvonta's defaults, validation, parsing), [`ui/settings-view.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/settings-view.ts) (the form), [`domain/transfer.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/transfer.ts) (the transfer file's vakioviitteet, events and links) and [`config.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/config.ts) (the storage keys).

## The bookkeeping section

The section "Kirjanpito" is a collapsed panel on the settings page. It is not part of the first-launch setup: the defaults work for [OP](Glossary#op) and the Finnish MobilePay portal as they are today. It should only change when a file format changes ([When formats change](When-Formats-Change)) or when the files are in English ([below](#names-of-an-english-report)). "Palauta oletukset" refills the section with the defaults (`Oletukset palautettu – tallenna, jos haluat pitää ne.`); the user still has to save.

Every name is compared with the files trimmed and case-insensitively. All OP columns are needed to recognise a statement ([tiliote](Glossary#tiliote)) even though only five are read, so that file recognition and its error messages are precise.

### Defaults

`DEFAULT_BOOKKEEPING`, verbatim:

| Field (`BookkeepingSettings`) | Form label | Default |
|---|---|---|
| `payerNames` | `Maksajan nimet (yksi per rivi)` | `VIPPS MOBILEPAY AS`, `VIPPS` |
| `statementExplanation` | `Tiliotteen selitys` | `VIITESIIRTO` |
| `referencePattern` | `Tilitysviitteen rakenne` | `^0?2(?<myyntipaikka>\d{8})001(?<paiva>\d{6})\d$` |
| `refIgnoreSpaces` | `Poista välilyönnit` | `true` |
| `refIgnoreLeadingZeros` | `Poista etunollat` | `true` |
| `types.sale` | `Rivityyppi: maksu` | `Toteutunut` |
| `types.refund` | `Rivityyppi: hyvitys` | `Hyvitys` |
| `types.fees` | `Rivityyppi: palkkiot` | `Palkkiot vähennetty` |
| `types.payout` | `Rivityyppi: tilitys` | `Maksu suunniteltu` |
| `types.topUp` | `Rivityyppi: saldon korotus` | `Laskutettu saldon korotus` |
| `types.creditNote` | `Rivityyppi: hyvityslasku` | `Hyvityslasku` |
| `types.correction` | `Rivityyppi: korjaus` | `Korjaus` |
| `opColumns.bookingDate` | `Kirjauspäivä` | `Kirjauspäivä` |
| `opColumns.valueDate` | `Arvopäivä` | `Arvopäivä` |
| `opColumns.amount` | `Summa` | `Määrä EUROA` |
| `opColumns.kind` | `Laji` | `Laji` |
| `opColumns.explanation` | `Selitys` | `Selitys` |
| `opColumns.payer` | `Saaja/maksaja` | `Saaja/Maksaja` |
| `opColumns.payerAccount` | `Tilinumero ja BIC` | `Saajan tilinumero ja pankin BIC` |
| `opColumns.reference` | `Viite` | `Viite` |
| `opColumns.message` | `Viesti` | `Viesti` |
| `opColumns.archiveId` | `Arkistointitunnus` | `Arkistointitunnus` |
| `mpColumns.salesPoint` | `Myyntipaikka` | `Myyntipaikka` |
| `mpColumns.shortNumber` | `Lyhytnumero` | `MSN/MobilePay-lyhytnumero` |
| `mpColumns.bookingDate` | `Kirjauspäivä` | `Kirjauspäivä` |
| `mpColumns.type` | `Tyyppi` | `Tyyppi` |
| `mpColumns.amount` | `Summa` | `Summa` |
| `mpColumns.balance` | `Saldo` | `Saldo` |
| `mpColumns.message` | `Viesti` | `Viesti` |
| `mpColumns.payoutReference` | `Tilitysviite` | `Tilaustunnus/Viite` |
| `mpColumns.plannedPayoutDate` | `Suunniteltu maksupäivä` | `Suunniteltu maksupäivä` |

What each one does is on [Recognition rules](Recognition-Rules) and [File formats](File-Formats). Note that the report's customer name and phone column names are not settings: they are fixed in `report.ts`, because they are only used to keep personal data out of the de-duplication key.

The test `has the documented defaults` in [`settings.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/settings.test.ts) pins these values.

### Names of an English report

The app has no setting for the files' language and does not guess it. A treasurer who downloads the MobilePay report in English types the English names over the defaults; the same field then no longer reads a Finnish report. The app's own language does not change these names.

| Field | English name |
|---|---|
| `types.sale` | `Capture` |
| `types.refund` | `Refund` |
| `types.fees` | `Fees retained` |
| `types.payout` | `Payout scheduled` |
| `types.topUp` | `Invoiced top-up` |
| `types.creditNote` | `Credit note` |
| `types.correction` | `Correction` |
| `mpColumns.salesPoint` | `Sales unit` |
| `mpColumns.shortNumber` | `MSN/MobilePay number`; in reports downloaded from 12.1.2027 on, `MSN/Vipps number`. The app accepts both when the setting has either |
| `mpColumns.bookingDate` | `Booking date` |
| `mpColumns.type` | `Type` |
| `mpColumns.amount` | `Amount` |
| `mpColumns.balance` | `Balance` |
| `mpColumns.message` | `Message` |
| `mpColumns.payoutReference` | `Order ID/Reference` |
| `mpColumns.plannedPayoutDate` | `Scheduled payout date` |
| `customerNameColumn` ([Maksuvalvonta](#the-maksuvalvonta-section)) | `Customer name` |
| `paymentIdColumn` (Maksuvalvonta) | `PSP reference` |

The names are from [Vipps MobilePay's documentation](https://developer.vippsmobilepay.com/docs/knowledge-base/settlements/) and have not been checked against a real report. [OP](Glossary#op)'s English names are not known, nor whether its file changes with the language; `statementExplanation` may then differ too. `ENGLISH_BOOKKEEPING` in [`fixtures.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/fixtures.ts) has the first sixteen for tests and the [example files](Testing#help-fixtures-and-the-guides-screenshots). The user guide has the same table in "Englanninkieliset tiedostot".

The transfer file carries these names, so a successor who uses MobilePay in the other language must change them after the import.

### Validation

`validateBookkeeping` runs when the settings are saved or exported. It trims every value and returns field errors keyed `bk:<field>`; the form shows each under its field, and a toast says `Tarkista punaisella merkityt kentät.`

| Field | Rule | Message |
|---|---|---|
| Payer names | One per line; blank lines dropped; at least one left | `Anna vähintään yksi maksajan nimi.` |
| Statement explanation | Not blank | `Anna tiliotteen selitys.` |
| Reference pattern | Compiles as a JavaScript `RegExp` | `Lauseke ei ole kelvollinen.` |
| Reference pattern | Contains the text `(?<myyntipaikka>` | `Lausekkeesta puuttuu ryhmä (?<myyntipaikka>…).` |
| Each row type | Not blank | `Anna rivityypin nimi.` |
| Each row type | Not the same name (case-insensitively) as an earlier type; reported on the later one | `Sama nimi on jo toisella rivityypillä.` |
| Each column name | Not blank | `Anna sarakkeen nimi.` |

The two check boxes have no rules. The `paiva` group is optional; without it the messages use the OP booking date.

### Reading stored or imported values

`parseBookkeeping` is tolerant: it takes what it can and falls back to the default **field by field**. A missing `bookkeeping` object gives all defaults; a payer list without a non-blank string, a blank or non-string text, or a non-boolean flag gives that field's default; within `types`, `opColumns` and `mpColumns` each missing or blank name gets its default. It does not validate the pattern; that happens in `validateSettings`, which runs on every load.

Two consequences for maintainers:

- **Changing a default in the code does not change anyone's stored settings.** Stored values win over defaults. After a format change, users must edit the field or press "Palauta oletukset" and save. Say so in the release notes and the guide.
- **Stored settings that no longer validate stop the app from starting.** `loadSettings` in [`services/db/read.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/services/db/read.ts) throws, and the user sees `Tietokantaa ei voitu avata.` It returns `null` only when there is no settings row, and only then does the app open the first-launch setup. The form validates before saving, so this cannot come from the form, but it can come from a new version: **if you make the validation stricter, add a migration** that makes the stored settings valid ([the schema](Architecture#the-schema)).

## The Maksuvalvonta section

The section "Maksuvalvonta" is a second collapsed panel, after "Kirjanpito", and is not part of the first-launch setup. Its fields (`TaxmanSettings`):

| Field | Form label | Default |
|---|---|---|
| `salesPoint` | `Tapahtumamyynnin myyntipaikka` (a select over the sales points) | The first sales point whose label contains `tapahtum`, else the first one with `event` (case-insensitively), else the first one |
| `customerNameColumn` | `MobilePayn sarake: asiakkaan nimi` | `Asiakkaan nimi` |
| `paymentIdColumn` | `MobilePayn sarake: maksun tunniste` | `PSP-viite` |
| `reminderTemplate` | `Muistutuspohja` | `null` = `DEFAULT_REMINDER` (Finnish and English) |
| `collectionTemplate` | `Perintäpohja` | `null` = `DEFAULT_COLLECTION` (Finnish and English) |
| `mappingTemplates` | `Mäppäyspohjat` (a list with "Poista"; empty: `Ei tallennettuja pohjia.`) | `[]` |

- The two column names are Maksuvalvonta's own and deliberately not in `mpColumns`: `detectKind` requires every `mpColumns` name, so adding them there would make a report without them unknown in Kirjanpito too.
- The template editors offer chips for the message keys (`{tapahtuma}`, `{summa}`, `{erapaiva}`, `{viite}`, `{nimi}`, `{linkki}`, `{saaja}`, `{tilinumero}`, `{bic}`) and list issues from `findTemplateIssues(t, MESSAGE_KEYS, false)`: an unknown key gives `Tuntematon kenttä …`, a missing payment link is not an issue. What the keys mean is on [Payment tracking](Payment-Tracking#copy-outputs). Perintä uses the same two templates.
- A mapping template holds a name and roles by header, never prices or answers, so it can travel in the transfer file. Templates are added from Maksuvalvonta ("Tallenna pohjaksi", toast `Pohja tallennettu.`); `app.ts` validates and stores the settings with the new template, or shows `Pohjaa ei voitu tallentaa.`
- "Palauta oletukset" resets the sales point, the column names and the templates (`Oletukset palautettu – tallenna, jos haluat pitää ne.`) and keeps the mapping templates.

**Validation** (`validateTaxman`): each column name must not be blank (`Anna sarakkeen nimi.`, keyed `tx:customerNameColumn` and `tx:paymentIdColumn`). A template that is blank or equal to its default is stored as `null`, so a changed default reaches everyone who never edited it.

**A missing sales point.** `effectiveSalesPoint` uses the stored number when it is still among the sales points, otherwise the default. A stored `''` means "never chosen" (first launch) and is not a replacement. When a stored number was replaced (deleted from the list, or a transfer file from elsewhere was imported), `salesPointNotice` gives `Tapahtumamyynnin myyntipaikkaa ei enää löydy myyntipaikoista, joten tilalle on valittu <nimi> (<numero>). Tarkista valinta ja tallenna.`; without any sales point it gives `Lisää myyntipaikka, niin Maksuvalvonta tietää, mistä tapahtumamaksut tulevat.` The form shows the notice under the select, re-evaluates it whenever the sales point rows change (so deleting the chosen one shows it before saving), and opens the collapsed panel when the notice shows on opening the settings (not during first-launch setup, which already requires a sales point). The stored value is kept until the user saves, so a replacement never disappears unnoticed; saving writes the effective value.

**Parsing** (`parseTaxman`) is tolerant field by field like `parseBookkeeping`: a missing `taxman` object gives the defaults, an unknown stored sales point is kept as it is, malformed mapping templates or roles are dropped.

## The rest of the settings

For completeness (`validateSettings` in `domain/settings.ts`):

| Field | Rule | Message |
|---|---|---|
| Association name | Not blank | `Anna yhdistyksen nimi.` |
| IBAN | Not blank; valid structure, country length and mod-97 check; stored grouped in fours | `Anna tilinumero IBAN-muodossa.` / `Tilinumero ei ole kelvollinen IBAN. Tarkista numerot.` |
| BIC | Optional; 8 or 11 characters | `BIC on 8 tai 11 merkkiä, esim. OKOYFIHH.` |
| Sales point name | Needed when the row has a number | `Anna myyntipaikalle nimi.` |
| Sales point number | 5–6 digits ([lyhytnumero](Glossary#lyhytnumero)), unique | `Lyhytnumerossa on 5–6 numeroa.` / `Sama numero on jo listalla.` |
| Accent | One of the seven ids, otherwise the default `sininen` | — |
| Template | Stored as `null` when blank or equal to the built-in default | — |

Fully blank sales point rows are ignored. The sales points matter to Kirjanpito only for names: a sales point ([myyntipaikka](Glossary#myyntipaikka)) whose number matches gets its Maksulinkit label in the results.

## Transfer file

"Vie tiedot" (export) saves `kirstunvartija-tiedot-<slug of the association name>.json`. The file is how the settings and the catalogue move to the next treasurer ([rahastonhoitaja](Glossary#rahastonhoitaja)) or another computer. Maksuvalvonta's decisions, per-event mappings and used payments are not in it, and neither are Perintä's cases ([perintätapaus](Glossary#perintätapaus)), the light/dark choice or the language. It does have the names the user typed for vakioviitteet, events and links.

**Open cases stay behind on purpose:** they hold names, e-mails and notes, so the treasurer settles or waives them before handing over. When there are any, `exportNote` in [`ui/debts/rows.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/ui/debts/rows.ts) says so beside "Vie tiedot": `N avointa perintätapausta ei siirry tiedoston mukana. Selvitä ne ennen kuin rahastonhoitaja vaihtuu.` An import does not change the cases already in the app. A copy of the whole database does contain them.

`toSettingsFile(settings, catalogue)` writes version 4:

- `app`: `"mobilepay-helper"`;
- `version`: `4`;
- `organisation`, `accent`, `template`, `bookkeeping` and `taxman` as stored;
- `salesPoints` as `{ label, number }` pairs (the internal ids are dropped);
- `standardRefs`, `events` and `links` as in the catalogue. A link has `eventId`, `reference` or neither; an event's link has an empty `due`, because the due date is the event's.

An example with invented data, the default bookkeeping settings and one mapping template:

```json
{
  "app": "mobilepay-helper",
  "version": 4,
  "organisation": {
    "name": "Esimerkkiyhdistys ry",
    "iban": "FI21 1234 5600 0007 85",
    "bic": ""
  },
  "salesPoints": [
    { "label": "Tapahtumat", "number": "12345" },
    { "label": "Kioski", "number": "23456" },
    { "label": "Jäsenmaksut", "number": "34567" }
  ],
  "accent": "sininen",
  "template": null,
  "bookkeeping": {
    "payerNames": ["VIPPS MOBILEPAY AS", "VIPPS"],
    "statementExplanation": "VIITESIIRTO",
    "referencePattern": "^0?2(?<myyntipaikka>\\d{8})001(?<paiva>\\d{6})\\d$",
    "refIgnoreSpaces": true,
    "refIgnoreLeadingZeros": true,
    "types": {
      "sale": "Toteutunut",
      "refund": "Hyvitys",
      "fees": "Palkkiot vähennetty",
      "payout": "Maksu suunniteltu",
      "topUp": "Laskutettu saldon korotus",
      "creditNote": "Hyvityslasku",
      "correction": "Korjaus"
    },
    "opColumns": {
      "bookingDate": "Kirjauspäivä",
      "valueDate": "Arvopäivä",
      "amount": "Määrä EUROA",
      "kind": "Laji",
      "explanation": "Selitys",
      "payer": "Saaja/Maksaja",
      "payerAccount": "Saajan tilinumero ja pankin BIC",
      "reference": "Viite",
      "message": "Viesti",
      "archiveId": "Arkistointitunnus"
    },
    "mpColumns": {
      "salesPoint": "Myyntipaikka",
      "shortNumber": "MSN/MobilePay-lyhytnumero",
      "bookingDate": "Kirjauspäivä",
      "type": "Tyyppi",
      "amount": "Summa",
      "balance": "Saldo",
      "message": "Viesti",
      "payoutReference": "Tilaustunnus/Viite",
      "plannedPayoutDate": "Suunniteltu maksupäivä"
    }
  },
  "taxman": {
    "salesPoint": "12345",
    "customerNameColumn": "Asiakkaan nimi",
    "paymentIdColumn": "PSP-viite",
    "reminderTemplate": null,
    "collectionTemplate": null,
    "mappingTemplates": [
      { "name": "Ilmoittautumislomake", "roles": { "Tunnus": "id", "Sähköposti": "email", "Nimi": "name1", "Jäsenyys": "price" } }
    ]
  },
  "standardRefs": [
    { "reference": "1834", "name": "Pikkujoulut", "archived": false }
  ],
  "events": [
    { "id": "e-2026", "reference": "1834", "name": "Pikkujoulut 2026", "start": "2026-11-01", "due": "2026-11-30", "status": "unchecked" }
  ],
  "links": [
    {
      "id": "l-1", "eventId": "e-2026", "reference": null, "label": "", "due": "",
      "url": "https://mobilepay.fi/Yrityksille/Maksulinkki/maksulinkki-vastaus?phone=12345&amount=15&comment=1834&lock=1",
      "phone": "12345", "amountCents": 1500, "lock": true, "savedAt": 1793520000000
    }
  ]
}
```

**Version 3** has only the settings: no `standardRefs`, `events` or `links`. **Version 2** is the same without `taxman`; Maksuvalvonta's section gets the defaults (a test pins this). **Version 1** is the same without `bookkeeping` and `taxman`. It was written before Kirjanpito existed, also by the app's predecessor with `"app": "mobilepay-link-generator"`. All three are still imported.

### Import

"Tuo tiedot" reads the file into the form, and nothing is stored until the user saves. Until then "Vie tiedot" is refused, because the file would mix the form's settings with the catalogue already in the app.

1. `isNewerFile`: a file of this app with a version above 4 is refused, because this version may not understand it.
2. `parseSettings` reads the settings tolerantly into a draft (missing strings become empty, a missing accent becomes the default, a sales point without an id gets a new one, bookkeeping and Maksuvalvonta as above). Without an `organisation` object, or with invalid JSON, the message is `Tiedosto ei ole Kirstunvartijan asetustiedosto.` The draft is validated only when the user saves.
3. `parseCatalogue` checks every row of the three lists, because the file is someone else's data. A row that cannot be used is left out and counted. Dates must exist, a link's address must be an `https` address of mobilepay.fi, and the number and amount in the address must agree with the row.
4. On save, `mergeCatalogue` adds what is new, in the same batch as the settings. **What is already in the app is never changed.** A [vakioviite](Glossary#vakioviite) is the same by its number, an event by its id or by its reference and start, and a link by its id or by the same address and target. So importing the same file twice adds nothing.

If you ever make an incompatible change, raise `SETTINGS_FILE_VERSION`; older versions of the app from 2.0.0 on then refuse the file.

The exported file contains the association's IBAN, sales points and event names, so the repository's `.gitignore` ignores `kirstunvartija-tiedot-*.json` (and the older `kirstunvartija-asetukset-*.json` and `mobilepay-asetukset-*.json`) in case one is saved into the project by accident.

## Storage keys

The settings are one JSON row in the [database](Architecture#data-and-storage). `localStorage` holds only these keys, `STORAGE_KEYS` in `config.ts`:

| Key | Content | Today |
|---|---|---|
| `mph-mode` | The light/dark choice: `"auto"`, `"light"` or `"dark"` | In use: it is needed before the first drawing. Per device, so not exported |
| `mph-lang` | The language of the app: `"fi"` or `"en"` | In use: it is needed before the database is open ([Startup](Architecture#startup)). Per device, so not exported |
| `mph-database-v1` | A marker that this computer has had a finished database | In use, so that a lost file is not taken for a first launch |
| `mph-settings-v1` | The settings before 2.0.0 | Read for the move, then left as a copy |
| `mph-saved-links-v1` | The saved links before 2.0.0 | Read for the move, then left as a copy |
| `mph-taxman-v1` | The decisions and mappings before 2.0.0 | Read for the move, then removed, because it holds personal data |

The last three are the source of the move and nothing writes them any more. Any key but `mph-lang` tells that the app has been used on this computer, and then it starts in Finnish when no language is stored. Do not rename a key: an update from 1.x would find no data. The `-v1` in the key names is a key version, unrelated to the transfer file version. Nothing from Kirjanpito is ever stored.
