# From the Page (من الورقة)

> Turn invoices into a checked table and an Excel file in the browser, in English and Arabic.

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white) ![Web Workers](https://img.shields.io/badge/Web%20Workers-555555?style=flat-square&logo=javascript&logoColor=white) ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)

## Overview

A web app that reads invoices (images or PDF), fills an editable table and waits for you to check it before export. Invoices are read on your device and are never uploaded.

## Features

- Reads supplier, number, date, amount before VAT, VAT, total and currency
- Checks the sum and 10% VAT, and marks fields that need a look
- Flags repeated invoices and keeps currencies apart
- Several invoices at once, with a ledger and monthly totals
- Excel download after every invoice is checked
- Works on laptop and phone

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
<td width="50%" align="center"><img src="images/04-about.jpg" alt="Accuracy and limits"><br><sub>Accuracy and limits</sub></td>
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
- write-excel-file

> [!NOTE]
> All people and records shown are made up. Accuracy was measured on computer-made invoices only: on 60 English and Arabic-English ones the total and date were right on 60, the supplier on 56 and the invoice number on 50. Arabic-only invoices read weaker, and Arabic-Indic digits and handwriting are not supported. Always check the values.
