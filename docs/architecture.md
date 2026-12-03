# Architecture

## From barcode to store

The Android app preserves leading zeros, completes the barcode on Enter and sends an authenticated HTTPS request. The .NET API resolves the depot and price list from the terminal’s saved store assignment and requires that assignment before serving a price.

## From ERP rows to sale units

The adapter binds barcode, depot and list in one parameterized, read-only SQL Server query per lookup. It selects the depot or general price per unit, validates currency, converts amounts to integer minor units and preserves missing prices. Conflicting mappings stop the lookup.

The kiosk highlights the scanned unit if priced, or the sole priced unit. Other priced units share prominence when the scan matches none. With campaigns enabled, the adapter reads price history. The kiosk shows a previous price only for a real reduction.

## How long a slow scan can occupy the service

The client’s lookup budget is four seconds. The API allows 3.5 seconds, caps SQL connection setup at two seconds and passes cancellation to SQL. It limits concurrent scans per device. An HTTP test verifies new scans succeed after a timeout releases the permits.

## What a scan leaves behind

The lookup’s event ID connects kiosk diagnostics with API timing. A worker writes lightweight receipts from a bounded queue to SQLite and deduplicates event IDs. Receipts omit barcodes, products and prices.
