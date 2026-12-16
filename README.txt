# MONEY OS v1.1

A lightweight personal expense, income and savings tracker.

## Features
- Monthly financial overview and available balance.
- Dedicated Income ledger with dated, editable and deletable income records.
- Income entries default to **Add to existing income**. You can choose **Replace monthly base** for an entry instead.
- Manual monthly income total adjustment that preserves the individual income records.
- Weekly income breakdown and Monday–Sunday expense reports.
- Daily expense tracking with categories and edit/delete.
- Monthly and long-term savings goals and transfers.
- Wishlist with priority and purchased status.
- Carry-forward or monthly-reset balance method.
- JSON export/import backups.
- Local browser storage. No account, framework, external library or network service is used.

## Income calculation
Monthly income is calculated from:
1. The month's base income (saved monthly base, or default salary).
2. All income entries marked **Add to existing income**.
3. The month's manual adjustment, if any.

An entry marked **Replace monthly base** becomes the active base for that month and remains visible in the income history. If there are multiple replacement entries, the most recently added replacement entry is the active base. Deleting it makes the previous replacement entry active again, or falls back to the saved monthly/default base.

The manual adjustment changes only the final total. It does not edit or delete income entries.

## Updating from v1.0
The app keeps the same localStorage key (`money-os-save-v1`). Existing v1.0 expenses, savings, wishlist, salary settings, monthly targets and balance settings are preserved. New income fields are initialized automatically when the old data is loaded.

Before replacing your hosted `index.html`, export a backup from Settings. After updating, open the app in the same browser on the same device. Your existing records should load automatically.

## Files
- `index.html` — the complete app.
- `README.txt` — this guide.

## Privacy
Records are stored in the browser's local storage on the device/browser where the app is used. They are not automatically sent to GitHub. Do not put private records, passwords or API keys into the source code or repository.
