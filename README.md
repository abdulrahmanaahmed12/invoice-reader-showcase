# Laqta (لقطة)

> Turn invoices into a checked table and an Excel file in the browser, in English and Arabic.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white) ![Web Workers](https://img.shields.io/badge/Web%20Workers-555555?style=flat-square&logo=javascript&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)

**Live:** https://laqta.abdulrahmanbh.com

## Overview

A web app that reads invoices (images or PDF), fills an editable table and waits for you to check it before export. Invoices are read on your device and are never uploaded.

## Features

- Reads supplier, number, date, amount before VAT, VAT, total and currency
- Reads a text PDF directly with no download, and the QR code on Saudi (ZATCA) invoices
- Share a picture or PDF to the installed app on Android
- Checks the sum and 10% VAT, and marks fields that need a look
- Flags repeated invoices and keeps currencies apart
- Several invoices at once, with a ledger and monthly totals
- Excel download after every invoice is checked
- Copy the table straight into Excel or Google Sheets; undo a removal
- Installs on a phone and works without internet after the first reading
- Straighten a tilted photo by dragging its corners; warns when a tax invoice shows no supplier VAT number
- Quarterly VAT workbook, pictures as a tidy zip, backup and restore
- A list of invoices worth a second look, what is still to be paid, and one file for the accountant
- Works on laptop and phone, with photo tips and samples that follow the interface language
- A report-a-problem button (an optional note and photo)
- The live site is checked automatically every day

## How it works

```mermaid
flowchart LR
    A[Image or PDF] --> B[Read on device]
    B --> C[Sum and VAT checks]
    C --> D{You review}
    D -- approved --> E[Ledger and months]
    E --> F[Excel file]
```

## Screenshots

<table>
<tr>
<td width="50%" align="center"><img src="images/01-check.jpg" alt="Check each invoice"><br><sub>Check each invoice</sub></td>
<td width="50%" align="center"><img src="images/02-ledger.jpg" alt="Ledger"><br><sub>Ledger</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/03-months.jpg" alt="Monthly totals"><br><sub>Monthly totals</sub></td>
<td width="50%" align="center"><img src="images/04-add.jpg" alt="Add invoices"><br><sub>Add invoices</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="images/05-arabic.jpg" alt="Arabic interface"><br><sub>Arabic interface</sub></td>
<td width="50%" align="center"><img src="images/06-phone.jpg" alt="On a phone screen"><br><sub>On a phone screen</sub></td>
</tr>
</table>

## Tech stack

- JavaScript
- Tesseract.js and PaddleOCR PP-OCRv5 models (WebAssembly)
- pdf.js
- jsQR
- write-excel-file

> [!NOTE]
> All people and records shown are made up. On 150 public English receipts the total was right on 88%, the date on 97% and the supplier on 79%. Arabic and mixed receipts are weaker: on 30 public Arabic-English receipts the total was right on 15, the date on 21 and the supplier on 13. Arabic-Indic digits are weak, and unclear pictures and handwriting are not read. Always check the values.
