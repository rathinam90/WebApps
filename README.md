# Expenses & Budget Tracker

Privacy-first, offline-capable personal expenses and budget tracker built in INR (`₹`) with two standalone HTML web apps, a starter Excel workbook, and a Google Sheets companion.

All financial data entered into the HTML apps stays **100% local in your browser** (`localStorage` / `IndexedDB`). Nothing is sent to GitHub or any external server.

---

## Apps & Files

| File | Description | Theme |
| --- | --- | --- |
| [index.html](https://www.google.com/search?q=.%2Findex.html) | Mobile-first landing page linking to all apps and spreadsheets | Light Neutral |
| [SttExpTrack.html](https://www.google.com/search?q=.%2FSttExpTrack.html) | **Statement Upload Edition** — bulk import `.xlsx`, `.xls`, `.csv`, and text-based `.pdf` bank/card statements | Deep Teal |
| [ManualExpTrack.html](https://www.google.com/search?q=.%2FManualExpTrack.html) | **SMS Quick-Paste Edition** — quick manual & SMS copy-paste entry with isolated local storage | Light Sky Blue |
| [Expense\_and\_Budget\_Tracker.xlsx](https://www.google.com/search?q=.%2FExpense_and_Budget_Tracker.xlsx) | Starter multi-tab Excel workbook with formulas, KPIs, and charts | — |

---

## Key Features

- **100% Offline & Self-Contained:** Zero external CDN scripts, fonts, or APIs. Works reliably from GitHub Pages even offline.
- **Smart Auto-Categorization:** Custom user rules (longest keyword wins) plus 150+ built-in Indian/Bengaluru merchant & UPI keywords across 13 expense categories, safely defaulting unmatched rows to **Miscellaneous**.
- **Duplicate Protection (`SttExpTrack.html`):** Normalizes `date + amount + description` to ignore duplicates both against saved entries and within the same uploaded file.
- **Multi-Sheet Excel & PDF Statement Upload (`SttExpTrack.html`):** Automatically selects the actual Transactions/Passbook tab over Summary sheets, maps common Indian bank/UPI column names, and supports text-based `.pdf` statements.
- **Receipt & UPI Screenshot Attachments:** Snap or attach a bill/screenshot on any expense entry; images are auto-compressed offline and viewable anytime via the `Bill` button.
- **Overview Date Range Filter:** Quick presets (`All Time`, `This Month`, `Last Month`, `Last 7 Days`, `Last 30 Days`, `This Year`) plus custom `From` / `To` dates.
- **1-Tap Recurring Bills & Archives:** Save Rent, SIPs, EMIs, and subscriptions once and post them in one tap; archive monthly snapshots locally.
- **Visual Feedback & Exports:** Live pie/bar/column/doughnut charts, non-blocking canvas blaster animation on Save/Update, universal UTF-8 `.csv` export, **Copy for Excel / Sheets**, and full JSON backup/restore.
- **Isolated Storage:** `SttExpTrack.html` and `ManualExpTrack.html` use separate storage keys so they never overwrite each other's data in the same browser.

---

## Using on iPhone (Safari)

1. Open your GitHub Pages URL (`https://<your-username>.github.io/<repo>/`).
2. Tap either app card (`SttExpTrack.html` or `ManualExpTrack.html`).
3. Tap **Share → Add to Home Screen** to install it as a full-screen offline app.

> **Note:** On iOS, downloading local `.html` files directly opens them in Quick Look instead of Safari/Chrome. Hosting via GitHub Pages gives you permanent browser storage, working CSV exports, and smooth animations.

---

## Backup & Privacy Tips

- **Regular backups:** Use the **Archive / Sync** tab inside either app to export a **JSON backup** periodically (includes attached receipts).
- **Statement PDFs:** Password-protected or scanned image-only PDFs cannot be decoded offline in the browser—unlock the PDF first or export your bank statement as `.csv` / `.xlsx`.
- **Safe for public repos:** This repository only holds the empty app files. Never commit personal statement files or exported JSON/CSV backups to a public GitHub repo.
