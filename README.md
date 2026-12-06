# BizPilot by Shimul

Offline-first multi-product business manager for Android, built with React, Vite and Capacitor.

## Features
- Sales, order and product inventory management
- Manual Meta campaign tracking and CSV import
- Expense, customer and supplier records
- Management accounting: P&L, balance-sheet snapshot and cash-flow summary
- Printable reports, CSV export, JSON backup and restore
- BDT currency and responsive mobile-first interface

## Android APK
GitHub Actions builds a debug APK on every push to main and on manual workflow dispatch. Open Actions, select Build BizPilot Android APK, then download the artifact from a successful run.

## Local data
Records are stored on the device. Export regular JSON backups. Clearing app data or uninstalling can erase local records.

## Accounting note
This first release is an operational management accounting tool. For a reconciled statutory balance sheet, also record opening balances, liabilities, supplier payments and owner withdrawals. Meta Ads API and courier API integrations are future extensions; manual entry and CSV import are available now.
