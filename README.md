# PURCHASE: Sethi Group procurement

A single-page purchase app for Sethi Group's companies. It covers:

- purchase requests (PR)
- RFQs and techno-commercial comparison
- purchase orders (PO)
- shipments
- GRN (goods received)
- items and vendors
- a dashboard

## Run it

Open `index.html` in a browser. It is one self-contained file and needs no server.

## Data

The file carries a snapshot of the live database, taken on 18 Dec 2026 at 12:00 IST. It has:

- 7 companies and 19 branches
- 46 items and 15 vendors
- 47 PRs, 9 RFQs and 48 POs
- 16 shipments and 26 GRNs
- users, masters and the activity log

The first time the page opens in a browser, the snapshot loads into that browser's storage. After that, every change you make stays in that browser only.

To start again from the snapshot, clear the site data for this page in your browser and reload.

The live app runs as a Claude artifact. There, all users share one database.

## Source

The page is artifact version `1797578514-6bcf`. The data was taken from the artifact's database on 18 Dec 2026, 12:00 IST.
