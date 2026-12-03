# Retail Price Checker

**Which price belongs on the screen? In a retail chain, the same barcode can cost different amounts in two stores and for each sale unit, and a shopper may scan a second item before the first reply arrives. I built Android price-check kiosks that answer both. Their .NET API on the chain's own Windows server has handled [over 6,900 lookups](docs/operations.md#read-the-production-figures), with the ERP query averaging about 16 ms.**

The store is resolved at the service, not on the tablet: the API reads each price from the chain's SQL Server ERP using the depot and price list saved for the authenticated terminal. On the kiosk, the latest scan owns the screen, so a late reply for an earlier item can never replace it. I delivered the Kotlin kiosk app, the API, the ERP integration, the installer and the handover as the sole engineer.

| At the shelf | Staff web panel |
| --- | --- |
| Scanning interrupts ads. The kiosk shows available unit prices and highlights the scanned unit when priced. | Staff test the ERP connection and configure branches. The API uses each terminal’s assigned depot and price list. |
| Between scans, kiosks rotate a shared playlist. | Staff upload and order images, set how long each image stays on screen with one shared timer, and choose which branches show the playlist. |
| Provisioned tablets return to kiosk mode after reboot and install updates when focused and idle. | Staff share or renew the setup code, name terminals, check reported versions and last contact, export usage and collect diagnostics. |

[Pricing architecture](docs/architecture.md) · [Why the latest scan wins](docs/decisions.md#let-the-latest-scan-own-the-screen) · [Installation, updates and field figures](docs/operations.md)

```mermaid
%%{init: {"flowchart": {"diagramPadding": 16, "nodeSpacing": 18, "rankSpacing": 48, "padding": 10}}}%%
flowchart TB
    K["Android barcode kiosk"] <-->|HTTPS| A[".NET API on Windows"]
    A -->|Queue usage<br/>receipt| W["Background<br/>writer"]
    A <-->|Prices by depot and list| E["ERP on SQL Server"]
    A -->|Read terminal<br/>assignment| C["Store<br/>configuration"]
    W ----> U["SQLite usage<br/>database"]
```

*The API reads the store's price from the ERP while a background worker records usage.*

## Which price belongs on the screen?

The API uses the terminal’s store assignment. For each sale unit, the API prefers the store’s eligible depot price, then the general price. Missing amounts stay unpriced. Packs use their own price entries. The kiosk highlights the scanned unit when priced and shows available unit prices.

![Android kiosk showing the scanned six-pack price in the main panel and the single-unit price beside it](assets/lookup.png)

*Real kiosk app with a test barcode, product and prices.*

Each completed barcode starts a lookup, even on a repeat. The app cancels the prior request and checks scan IDs so old replies and timers cannot change the new result.

## What the field record shows

Live ERP lookups were reported in October 2026. [Field measurements](docs/operations.md#read-the-production-figures) give outcomes, terminal counts and price-source timing. [Office tests](docs/operations.md#office-verification) cover physical scan timing, provisioning and release recovery.

[Profile](https://github.com/berkaybakac) · [Case-study index](https://github.com/berkaybakac/berkaybakac/blob/main/case-studies.md#retail-price-checker) · Related work: [Turnstile](https://github.com/berkaybakac/turnstile-case-study), [Kadans](https://github.com/berkaybakac/kadans-case-study), [Tellal](https://github.com/berkaybakac/tellal-case-study), [Guardian Pickup](https://github.com/berkaybakac/guardian-pickup-case-study) and [Restaurant Order Pickup](https://github.com/berkaybakac/restaurant-pickup-case-study).
