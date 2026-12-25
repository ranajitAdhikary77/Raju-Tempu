RAJU TEMPU - Cross-platform Transport Management System (Version 1)

WHAT IS INCLUDED
- Responsive app interface for Android phones and Windows computers.
- Offline-first local storage using IndexedDB.
- Challan register with automatic RT-0001 numbering.
- Challan editing, searching and A4 print layout.
- Customer and vendor directory.
- Money received / money paid register (Cash, UPI, Bank Transfer, Cheque).
- Payment links to challans and balance tracking.
- Business expense register.
- Dashboard and basic reports.
- CSV export and full JSON backup/restore.
- PWA service worker for caching the app shell.

IMPORTANT LIMITATIONS
1. This is a LOCAL DEVICE version. Data is stored separately in the browser on each device.
2. Cloud synchronization, shared 2-3 user login, role permissions, central PostgreSQL database,
   conflict resolution and hosted deployment are NOT activated in this package.
3. Do not assume records entered on Android will automatically appear on Windows.
   Use backup/restore to move records between devices for now.
4. This is not a statutory accounting, GST, tax filing or audited bookkeeping system.
5. Test with sample records and keep paper records during the transition.

HOW TO USE ON WINDOWS
1. Extract this ZIP into a folder.
2. For best offline/PWA support, serve the folder locally or host it on HTTPS.
   If Python is installed, open a terminal in this folder and run:
       python -m http.server 8000
3. Open http://localhost:8000 in Chrome or Edge.
4. To install, use the browser menu > Install app (when served from localhost or HTTPS).

HOW TO USE ON ANDROID
1. Upload the extracted folder to an HTTPS web host (or use a developer to deploy it).
2. Open the HTTPS address in Chrome.
3. Choose menu > Add to Home screen / Install app.
4. Open the installed app. It can load its cached app shell offline after the first visit.

A4 PRINTING
- Open Challans, choose Print, and select A4 paper in the print dialog.
- On Android, select a connected or network printer / Save as PDF if available.

BACKUPS
- Open Backup & Settings > Download full backup.
- Store the JSON backup in a secure location.
- Restore only a backup you trust. Keep more than one backup copy.

NEXT PRODUCTION STEP
A production shared system needs HTTPS hosting, authentication, a central API and database,
per-user permissions, automated backups, and tested offline synchronization. Do not put real
customer or financial data into a public/shared test host.
