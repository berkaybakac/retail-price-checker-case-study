# Retail Price Checker

I built in-store Android price-check kiosks for a regional retail chain. From October through 21 November 2026 they recorded **6,945 scans**, and its ERP returned a product or a clear "not found" for **99.9%** of them, with the API's ERP lookup averaging **15.9 ms**.

I delivered the Kotlin kiosk app, the .NET API on the chain's Windows server, the SQL Server ERP integration, the installer and the handover end to end as the sole engineer. On 21 November three registered terminals were scanning across two branches; the central API is designed for up to 30 terminals on the chain's existing network. Two details mattered at the shelf: the same item can carry different prices by store and sale unit, and when a shopper scans a second item, a late reply for the first one must never take over the screen.

## At a glance

| Part | Responsibility |
| --- | --- |
| Android kiosk app · Kotlin | Reads the barcode, shows the price of the scanned sale unit and returns to kiosk mode after a power cycle. |
| .NET API · C# and ASP.NET Core | Authenticates each terminal and takes its depot and price list from the terminal's store assignment. |
| ERP integration · SQL Server | Reads live product and unit prices with a parameterized, read-only query. |
| Device management · operator panel and SQLite | Provides the enrollment code and shows store assignments, versions, last contact and monthly scan outcomes. |

```mermaid
%%{init: {"flowchart": {"diagramPadding": 40}}}%%
flowchart TB
    K["Android barcode kiosk"] <-->|HTTPS| A[".NET API on Windows"]
    A -->|Read terminal assignment| C["Store configuration"]
    A <-->|Read prices for the assigned depot and list| E["ERP on SQL Server"]
    A -->|Queue usage receipt| W["Background writer"]
    W --> U["SQLite usage database"]
```

*The API reads the store's price from the ERP while a background worker records usage.*

## Which price belongs on the screen?

The kiosk sends the barcode, and the service uses the terminal's store assignment to look up unit prices. A depot-specific price takes precedence over the general price for that unit, and a pack size alone never establishes what a pack costs. The kiosk gives the scanned unit the main position and hides units with no price.

![Android kiosk showing the scanned six-pack price in the main panel and the single-unit price beside it](assets/lookup.png)

*The real app with a test product: the scanned six-pack's price leads, the single unit's price sits beside it.*

Each completed barcode is a new scan, even when the shopper scans the same item twice. The app cancels the previous request and checks the scan ID before it changes the display. A late response cannot replace the new item, and the first item's timer cannot dismiss the second.

## What the field record shows

In production since October 2026. On 21 November, three registered terminals recorded scans across two store assignments. Of the 6,945 scans, 6,196 (89%) matched a product; the other 740 were barcodes for which the chain's ERP held no active product, and the kiosk told the shopper so. All nine scans the API classified as source unavailable came in October; every scan from 1 to 21 November was answered.

Usage counting stays off the shopper's path: a locked usage database can cost a count, never a price. In a 28 September 2026 office test on physical hardware with a test price source, the 95th percentile from the first scanner key to the matching display frame was 195 ms across 107 successful scans.

## Read more

- [Architecture: from barcode to store price](docs/architecture.md)
- [Design decisions and trade-offs](docs/decisions.md)
- [Provisioning, updates and field figures](docs/operations.md)

More of my work is on [my profile](https://github.com/berkaybakac). Other production case studies: [Turnstile](https://github.com/berkaybakac/turnstile-case-study), [Kadans](https://github.com/berkaybakac/kadans-case-study), [Tellal](https://github.com/berkaybakac/tellal-case-study), [Guardian Pickup](https://github.com/berkaybakac/guardian-pickup-case-study) and [Restaurant Order Pickup](https://github.com/berkaybakac/restaurant-pickup-case-study).
