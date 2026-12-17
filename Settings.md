# Settings

Settings are entered on first launch and edited at `#/asetukset`. They hold the association's details, the sales points, the accent colour, the payment instruction template and the bookkeeping rules. This page concentrates on the bookkeeping part, which Bookkeeper's Helper depends on.

Code: [`domain/settings.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/settings.ts) (the whole model, the settings file), [`domain/bookkeeping/settings.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/bookkeeping/settings.ts) (bookkeeping defaults, validation, parsing), [`ui/settings-view.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/ui/settings-view.ts) (the form), [`services/storage.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/services/storage.ts) and [`config.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/config.ts) (storage).

## The bookkeeping section

The section "Kirjanpito" is a collapsed panel on the settings page. It is not part of the first-launch setup: the defaults work for [OP](Glossary#op) and the Finnish MobilePay portal as they are today. It should only change when a file format changes ([When formats change](When-Formats-Change)). "Palauta oletukset" refills the section with the defaults (`Oletukset palautettu – tallenna, jos haluat pitää ne.`); the user still has to save.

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

The test `has the documented defaults` in [`settings.test.ts`](https://github.com/jerealeksanteri/mobilepay-helper/blob/main/src/domain/bookkeeping/settings.test.ts) pins these values.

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
- **Stored settings that no longer validate** (for example a pattern edited by hand into something invalid) make `loadSettings` return `null`, and the app opens the first-launch setup. This cannot happen through the form, which validates before saving.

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

Fully blank sales point rows are ignored. The sales points matter to Bookkeeper's Helper only for names: a sales point ([myyntipaikka](Glossary#myyntipaikka)) whose number matches gets its Link Generator label in the results.

## Settings file

"Vie asetukset" (export) saves the validated settings as `mobilepay-asetukset-<slug of the association name>.json`; "Tuo asetukset" (import) reads such a file into the form, which the user then checks and saves (`Asetukset tuotu – tarkista ja tallenna.`). The file is how settings move to the next treasurer ([rahastonhoitaja](Glossary#rahastonhoitaja)) or another computer. Saved links and the light/dark choice are not in it.

`toSettingsFile` writes version 2:

- `app`: `"mobilepay-helper"`;
- `version`: `2`;
- `organisation`, `accent`, `template` and `bookkeeping` as stored;
- `salesPoints` as `{ label, number }` pairs (the internal ids are dropped).

An example with invented data and the default bookkeeping settings:

```json
{
  "app": "mobilepay-helper",
  "version": 2,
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
  }
}
```

**Version 1** is the same without `bookkeeping`. It was written before Bookkeeper's Helper existed, also by the app's predecessor with `"app": "mobilepay-link-generator"`. It is still imported, and the bookkeeping section gets the defaults.

How import decides: `parseSettings` does not look at `app` or `version` at all. Any JSON object with an `organisation` object is read tolerantly into a draft (missing strings become empty, a missing accent becomes the default, a sales point without an id gets a new one, bookkeeping as above); anything else, or invalid JSON, gives `Tiedosto ei ole MobilePay Helperin asetustiedosto.` The draft is filled into the form and validated only when the user saves. If you ever make an incompatible change, bump `version` and make `parseSettings` check it.

The exported file contains the association's IBAN and sales points, so the repository's `.gitignore` ignores `mobilepay-asetukset-*.json` in case one is saved into the project by accident.

## Storage keys

Everything is in the browser's (or the desktop webview's) `localStorage`, per device, under the keys in `STORAGE_KEYS` in `config.ts`:

| Key | Content |
|---|---|
| `mph-settings-v1` | The validated `Settings` object as JSON: like the settings file, but without `app` and `version`, and sales points keep their internal `id` |
| `mph-saved-links-v1` | The Link Generator's saved links (an array of payments with `savedAt`) |
| `mph-mode` | The light/dark choice: `"auto"`, `"light"` or `"dark"`; per device, so not exported |

The `-v1` in the key names is a key version, unrelated to the settings file version. Every access is wrapped in `try`: if storage is unavailable or throws, the app keeps working for the session with defaults. Nothing from Bookkeeper's Helper is ever stored.
