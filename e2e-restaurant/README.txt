E2E Restaurant - UI pages
=========================
Open index.html in a browser (needs internet for the fonts).

All four modules are inside index.html and open by address ending:
  index.html            -> Customer (QR landing)
  index.html#customer   -> Customer
  index.html#admin      -> Admin dashboard   (default PIN 1234)
  index.html#kitchen    -> Kitchen dashboard (default PIN 2345)
  index.html#waiter     -> Waiter dashboard  (default PIN 3456)

Change PINs in Admin > Access.

Notes:
- Data is stored in the browser (localStorage). Tabs in the same browser stay in sync.
  Different devices do not share data until a backend/database is added.
- The PIN screen is a browser-side lock, not real security.
