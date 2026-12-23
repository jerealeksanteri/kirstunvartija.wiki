# Glossary

The app works with Finnish bank and MobilePay files, and its users are Finnish treasurers, so the wiki keeps the Finnish domain terms as they are. Each term below has a short explanation in plain English. Other pages link the first mention of a term to its entry here.

Row type names (`Toteutunut`, `Maksu suunniteltu`, …) are the values of the `Tyyppi` column in the Finnish MobilePay portal's report. Column names are listed on [File formats](File-Formats), not here.

## Names of the tools

The app is in Finnish and in English. The wiki uses the Finnish names of the tools. The English interface and the English guide use these:

| Finnish | English |
|---|---|
| Maksulinkit | Payment links |
| Vakioviitteet | Standard references |
| Kirjanpito | Bookkeeping |
| Maksuvalvonta | Payment tracking |
| Perintä | Collection |

## Names in the code

Until MobilePay Helper 1.2.0 the app and its tools had English names. The code keeps some of them: `taxman` is Maksuvalvonta, `bookkeeping` is Kirjanpito and `links` is Maksulinkit. Perintä came later, and its code word is `debt`. The app identifier and the storage keys keep `mobilepay-helper` or its short form `mph`, because changing them would lose stored data; the package names and the transfer file's `app` field keep it too. The repository was called `mobilepay-helper` until 1.3.0. GitHub redirects the old address, which 1.3.0 and earlier versions link to, as long as no new repository takes that name.

## Terms

### Henkilökohtaiset tiedot

"Personal information". An option in the MobilePay portal's report download dialog. Only a report downloaded with this option has the `Viesti` column (the payer's message), which carries the vakioviite. Without it the app cannot split sales by reference, so it rejects the file and tells the user to download it again with this option. The same option adds the customer's name and a masked phone number to the file.

### hyvitys

"Refund". Money returned to a customer. In the MobilePay report it is a row of type `Hyvitys` with a negative `Summa`. The app lists every refund separately and gives each its own voucher line, because a refund usually returns one event's ticket and is booked to that event's account and project.

### Hyvityslasku

"Credit note". A MobilePay row type for a credit against an earlier MobilePay invoice. Rare. The app books it as an "other" line on which the user chooses the account in Kitsas.

### ilmoittautuminen

"Registration". One response to an event's MS Forms registration form: one row of the export, one person who must pay. Under the ticket terms every registrant pays, and there are no refunds or cancellations. [Payment tracking](Payment-Tracking) matches registrations to MobilePay payments and bank transfers.

### kirjauspäivä

"Booking date". The date a transaction is booked. There are two of them, and the app keeps them apart: the OP statement's `Kirjauspäivä` (when the bank booked the payout) and the MobilePay report's `Kirjauspäivä` (when MobilePay booked each sale, fee or payout row). The previous-year split compares the year of the one with the year of the other.

### Kitsas

The Finnish bookkeeping program the association uses ([kitsas.fi](https://kitsas.fi/docs/)). The user imports the cleaned statement into Kitsas and enters the voucher lines there by hand. The app copies nothing from Kitsas: accounts and projects are chosen in Kitsas.

### Korjaus

"Correction". A MobilePay row type for a manual balance adjustment by MobilePay. Booked as an "other" line with the account chosen in Kitsas.

### lyhytnumero

"Short number". The 5–6 digit MobilePay number of a sales point, shown in the report's `MSN/MobilePay-lyhytnumero` column. It is the key that ties the report, the settlement reference and Maksulinkit's sales points together. The app strips leading zeros before comparing.

### Maksu suunniteltu

"Payout scheduled". The MobilePay row type that moves the sales point's balance to the bank. Its `Summa` is minus the payout, its `Tilaustunnus/Viite` is the tilitysviite, and after it the balance is zero. It is the only row that closes a settlement period.

### myyntipaikka

"Sales point". A MobilePay sales unit with its own short number, for example one per event type or a kiosk. MobilePay pays each sales point out separately, and the app sums and books each separately.

### OP

OP Financial Group, the association's bank. The app reads OP's account statement export (CSV). Other banks are not supported, although the column names are settings.

### palkkio

"Fee". What MobilePay charges per payment. The report shows it twice: per payment in the `Palkkio` column of a `Toteutunut` row, and as one `Palkkiot vähennetty` row per day. The app reads only the latter.

### Palkkiot vähennetty

"Fees deducted". The MobilePay row type that deducts the day's fees from the balance (negative `Summa`). The app's fee total is the sum of these rows, so a fee is never counted twice.

### perintätapaus

"Collection case". One person, one event and one missing amount that the treasurer is still waiting for. Someone who owes for two events has two cases. A case is made only when the treasurer moves an unpaid or short registrant from Maksuvalvonta to Perintä, and it is deleted when the treasurer closes it as paid or waived. Marking the event checked does not delete it. See [Payment tracking](Payment-Tracking#collection-cases). In the code: `Debt`.

### rahastonhoitaja

"Treasurer". The association's volunteer who keeps the books once a month. The role usually changes every year, which is why the app must be usable without anyone explaining it.

### ristikohdistus

"Cross-assignment". In [Payment tracking](Payment-Tracking#cross-assignment), a payment that belongs to one selected event but whose payer matches a registrant of another selected event is suggested for that other event instead, with the reason `Maksussa on tapahtuman … viite.`, or `Maksu tuli tapahtuman … aikana.` when both have the same vakioviite. It is never assigned automatically.

### saldon korotus

"Balance top-up". When refunds and fees exceed sales, the sales point's balance goes negative, and MobilePay invoices the deficit. In the report this is a row of type `Laskutettu saldon korotus` with a positive `Summa`. The invoice itself is paid from the bank account separately; the app only tells the user to book the invoice with its payment.

### siirtosaamiset

"Accrued receivables" across the year end. In January, a settlement paid out in January can contain December sales. With a calendar-year fiscal year, the December part belongs to the previous year's books as a receivable, and the January bank payment clears it. The app shows those rows in their own section.

### tapahtuma

"Event". Something the association collects payments for, for example this year's Christmas party. An event has a name, a start date, an optional due date and its payment links, and it belongs to one vakioviite. The same vakioviite can have an event every year; the start dates tell which event a payment belongs to. [Payment tracking](Payment-Tracking#events) checks one event's payments at a time or several together. In the code: `EventItem`.

### tiliote

"Bank statement". Here, the OP account statement for one month (or any range) as a CSV file. The app removes the MobilePay payout rows from it and lets the user download the rest byte for byte.

### tilitys

"Settlement" (payout). One payout of one sales point's balance to the bank. On the statement it is one row; in the report it is a settlement period: every row since the previous `Maksu suunniteltu` row, that row included.

### tilitysviite

"Settlement reference". The reference number MobilePay puts on a payout's bank transfer. In the report it is in `Tilaustunnus/Viite` of the `Maksu suunniteltu` row; on the statement it is in `Viite`, without the leading zero and grouped in fives. It is how the app ties a statement row to its settlement.

### tosite

"Voucher". A bookkeeping document with debit and credit lines and its attachments. The app computes one voucher's lines per sales point.

### Toteutunut

"Completed". The MobilePay row type for a sale (a completed payment). Positive `Summa` (gross). `Viesti` is the payer's message, which holds the vakioviite when the payment link set one.

### Tuonti-tosite

"Import voucher". In this project, the voucher in Kitsas on which the treasurer books one sales point's MobilePay settlements of the month, and to which the voucher attachment is attached. Kitsas uses the Tuonti type for entries imported from a CSV file ([Kitsas: Vientien tuominen CSV-tiedostosta](https://kitsas.fi/docs/kirjaus/tuonti/)); the app does not create the voucher, the user enters its lines.

### vakioviite

"Standard reference". A Finnish reference number (viitenumero with a 7-3-1 check digit) that the bookkeeping uses for one income stream, for example the yearly Christmas party. It can be used again every year, for a new event. Kitsas issues them. Maksulinkit puts it in the payment link's comment, so it comes back in the report's `Viesti`, and the app splits gross sales by it.

### viite

"Reference". A Finnish bank reference number in general. On the statement, the `Viite` column; in this app usually either a tilitysviite (on payout rows) or a vakioviite (in a payment's message).

### yhteydenotto

"Contact". A date and a way (Muistutus, Perintä or Muu: reminder, collection or other) in which the treasurer has contacted the person of a perintätapaus. The treasurer records it by hand, because the app sends no messages and does not know whether a copied one was sent. A case without contacts is in the group "Ei yhteyttä", the others in "Odottaa maksua". In the code: `DebtContact`.
