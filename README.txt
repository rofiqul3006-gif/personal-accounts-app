PERSONAL ACCOUNTS — ANDROID OFFLINE APP

Files:
- index.html: app
- manifest.webmanifest and sw.js: install/offline support when served from HTTPS

Quick test:
1. Open index.html in a browser. Entries are saved in that browser's local storage.
2. For reliable Android installation as an app icon and service-worker offline caching, publish this folder to a private HTTPS static host, open its URL in Chrome on Android, then use Chrome menu > Add to Home screen / Install app.
3. After the first successful load, it can run offline. Keep backups using Data > Export backup (JSON).

Important:
- Data stays in the browser on this device; it does not sync to other devices.
- Export backups regularly. Clearing browser storage can erase records.
- The workbook supplied contained column headings only, no transaction rows. The app follows those headings:
  Purchase: date, item, purchase quantity, rate, expenses, extra expenses, total expenses.
  Sales: date, item, quantity, rate, amount, profit, lose, analysis.
- Profit/loss is calculated using weighted-average purchase cost per item, including purchase expenses allocated into unit cost. Confirm this accounting method suits your needs before relying on reports.
- This is a PWA package, not a signed APK. A native APK requires Android build/signing tools.
Deployment refresh
