POCKET LEDGER v0.2 — PWA BUILD
=============================
This is a local-first, manual finance tracker. All files in this folder must be
served together at the same HTTPS origin/path. No server-side database is required.

PREVIEW: Open index.html in a browser for the interface. The downloaded local-file
preview cannot register the offline service worker. Storage behavior can vary.
INSTALL: Host this entire folder on an HTTPS static host, visit index.html in
Safari on iPhone, use Share > Add to Home Screen, then launch once while online.
On future visits, the service worker is designed to cache the app shell offline.

Choose Start fresh for your own accounts or Explore sample data for fictional
records. Export JSON backups via Settings. Existing v0.1 demo backups can be
imported and are marked demo. Start fresh or reset before using actual data.
Investment prices, quantities, average costs and USD/PHP rate are manual.
Investment holdings are independently tracked; buying/selling does not debit
or credit a cash account automatically. Enter corresponding account movements
manually as appropriate. No live quotes, bank access, authentication, encryption,
or cloud synchronization. JSON backups contain unencrypted personal data.
Do not share them publicly. Clearing storage can remove the ledger.

VALIDATION: JavaScript syntax; simulated DOM calculation and data-validation
checks passed. Browser end-to-end and physical iPhone installation have not
been tested because a working Chromium binary was unavailable. Test first using
fictional records. This package is not deployed to a host.
