# Byte-exact outputs

The app produces two files, and neither is written by serialising parsed data. Both are cut from the original bytes the user dropped:

- the **cleaned statement**: the [OP](Glossary#op) statement ([tiliote](Glossary#tiliote)) minus the MobilePay payout rows;
- the **voucher attachment**: per sales point ([myyntipaikka](Glossary#myyntipaikka)), the MobilePay report's header and the original rows of this statement's settlements.

Re-serialising would risk changing what [Kitsas](Glossary#kitsas) or an auditor sees: the encoding, quoting, number formats, line endings, a BOM, or a column the app never parsed. Cutting bytes cannot change any of that. Both files are built only while the [download gate](Download-Gate) is open, and only saved when the user asks.

## Byte ranges from the CSV reader

[`readCsv`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/csv.ts) records for every record (the header too) `byteStart` and `byteEnd` in the original bytes. `byteEnd` is exclusive and **includes the record's line terminator** (LF or CRLF), or nothing if the file ends without one.

- With a BOM, the first record starts at byte 3. The BOM belongs to no record.
- Blank lines are not records; their bytes fall between records.
- A quoted field may span several physical lines; the record's range covers all of them.
- The offsets are counted in the file's own encoding: re-encoded UTF-8 length for UTF-8, one byte per character for Windows-1252 (every byte decodes to exactly one character in that encoding, so the counts line up).

The test `records byte ranges that slice back to the original record` slices every record back out and compares.

## Cleaned statement

[`cleanStatement(bytes, table, removeRecords)`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/clean.ts) returns the original bytes with the byte ranges of the removed records cut out. Nothing else is touched: the header, every other row, the BOM, blank lines, the encoding, the line endings and the presence or absence of a final newline stay as they were.

```
original:  [BOM][header⏎][row 1⏎][MobilePay row⏎][row 2⏎][MobilePay row]
cleaned:   [BOM][header⏎][row 1⏎][row 2]
```

The one adjustment is at the end. If the original file did not end with a newline and its **last** record is removed, cutting that record leaves the previous record's terminator at the very end. That terminator (CRLF or LF) is dropped, so the output also ends without a newline, as the original did. If nothing is removed, the original bytes are returned unchanged.

Only rows recognised as `mobilepay` are removed ([Recognition rules](Recognition-Rules#mobilepay-rows-on-the-statement)). The file name is `<original name without extension>-ilman-mobilepay.csv`, for example `tiliote-ilman-mobilepay.csv`; a name without an extension just gets the suffix.

Tests in [`clean.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/clean.test.ts): only the given records go and every other byte stays (on a Windows-1252 file with CRLF line endings); a missing final newline is kept when the last record is removed; nothing removed gives identical bytes; a BOM and blank lines survive. `index.test.ts` checks the cleaned statement of a whole run.

## Voucher attachment

The attachment replaces the whole MobilePay report as the attachment of a sales point's [Tuonti-tosite](Glossary#tuonti-tosite) in Kitsas. It holds exactly the background of the voucher: the report's header line and every row of the sales point's settlements on this statement (sales, refunds, fees, other rows and the `Maksu suunniteltu` rows). In January this includes the previous year's rows of a cross-year settlement, because they belong to the same settlement.

It is built per sales point by [`buildAttachment`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/attachment.ts) from the periods matched to the statement (statuses `ok`, `difference` or `check`; the gate being open means all are `ok`), the parsed report files and the statement's date range.

1. **Collect rows per source file.** Each `ReportRow` knows its file (`source`) and byte range. The rows of all periods are grouped by file, in the order in which the files first appear in the settlements, and de-duplicated by `byteStart`. Rows that overlapping reports share were already reduced to one copy when the ledger was built, so each row appears once, taken from the file the ledger used.
2. **Compare the headers** of all files used (see [Different headers](#different-headers)).
3. **Write the BOM** (`EF BB BF`) if the first file had one.
4. **Copy the first file's header record** byte for byte, its line terminator included.
5. **Copy each file's rows** in the file's own byte order, so a newest-first report stays newest first. Each row is the exact slice `bytes[byteStart, byteEnd)`.

### Seams

A row's slice includes its line terminator, so rows simply follow each other, with one exception: the last record of a file may have no terminator. If another row follows it, a line ending is inserted between them, and it is **the line ending of the file the unterminated row came from** (CRLF if that file's header ends in CRLF, otherwise LF). Exactly one line ending is inserted at a seam; a row that already ends in LF gets nothing extra. The attachment's own last row keeps whatever ending it had in its file.

### Different headers

The header records are compared **byte for byte**, without their line terminators and without a BOM (the BOM is outside the header record). If any file's header differs from the first file's, the attachment is not built for that sales point, and its card shows instead of the button:

`Raportit ovat eri muodossa. Lataa myyntipaikan raportti yhtenä tiedostona, niin liite voidaan muodostaa.`

This happens for example when the user mixes a report downloaded with and one without extra columns, in a different portal language, or before and after the [column rename of 12 January 2027](File-Formats#the-short-number-column-from-12-january-2027). Merging differently shaped rows under one header would produce a file whose columns do not line up, so the app does not guess. Downloads of the cleaned statement and the voucher lines are not affected.

### Contents and privacy

Every column is copied, including `Asiakkaan nimi` and `Asiakkaan puhelinnumero`. They are still never parsed; they only travel as raw bytes inside the copied rows. Because the file therefore holds personal data, it is created only on the user's request, and the card says so ("Liite sisältää maksajien nimiä – säilytä se kirjanpidon liitteenä."). With a combined report, only this sales point's rows are included.

The file name is `MobilePay_<short number>_<first statement date>_<last statement date>.csv` with ISO dates, for example `MobilePay_12345_2026-01-05_2026-01-30.csv`. The underscores work on every operating system.

The button is on the sales point's card under "Summat myyntipaikoittain", or on its previous-year card if the sales point only has previous-year rows.

### Tests

[`attachment.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/attachment.test.ts) covers: header and rows byte for byte; newest-first order kept; a combined report filtered to one sales point; overlapping reports giving each row once; a file ending without a line break; exactly one LF or CRLF at a seam; the unterminated row's own line ending; mixed headers refused; the file name; names and phones kept in the copied rows. [`index.test.ts`](https://github.com/jerealeksanteri/kirstunvartija/blob/main/src/domain/bookkeeping/index.test.ts) checks that the attachment's sums equal the voucher ([Download gate](Download-Gate#the-attachment-follows-the-same-rule)), that a cross-year settlement includes the previous-year rows, that file indices stay aligned when failed or unknown files come first, and that there are no attachments while the gate is closed.
