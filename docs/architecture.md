# Architecture

## From barcode to store

The scanner delivers key events to the Android app. The app preserves leading zeros, completes the barcode on Enter and sends an authenticated HTTPS request. The .NET API looks up the terminal in its configuration database, and its store assignment supplies the ERP depot and price list for the query. The API requires that assignment before it serves a price; a terminal never sends its own depot.

## From ERP rows to sale units

The C# adapter binds the barcode, depot and list as parameters to a fixed, read-only SQL Server query, one command per lookup. A product can have several sale units. The adapter chooses the depot or general price separately for each unit, checks the currency and converts the amount to integer minor units. Missing amounts stay missing, and conflicting product or unit mappings make the adapter reject the result rather than guess.

The Android view gives the scanned unit the main price position. If there is only one unit, it takes that position; when the match is ambiguous, the priced units get equal weight. With campaigns enabled, the query also reads price history, and the screen shows a previous price only when the campaign price is a real reduction.

## How long a slow scan can occupy the service

The client gives a lookup four seconds in total. Within that window, the API allows 3.5 seconds for its work and bounds SQL connection setup at two seconds. It limits concurrent scans per device and passes cancellation down to the database call. HTTP pipeline tests confirm that cancelled requests return every concurrency permit for the next scans.

## What a scan leaves behind

A scan ID connects client diagnostics to the API and the price-source timing. The API offers a minimal usage receipt to a bounded in-memory queue, and a background worker writes it to SQLite, deduplicated by event ID. The operator can trace a slow call and count lookup outcomes, while the usage record keeps no barcode, product or price.
