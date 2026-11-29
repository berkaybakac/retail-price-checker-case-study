# Operations

## Provision the server and the terminals

The Windows installer starts the service before the ERP connection is configured, so an operator can reach the setup panel. The panel tests the proposed SQL connection before saving it and protects the saved settings with Windows DPAPI. A failed save keeps the previous configuration.

Android provisioning sets the app as device owner, enables lock-task kiosk mode and registers it as the permanent Home app. A physical power-cycle check confirmed that the kiosk opens without a launcher prompt. On 4 November 2026, I provisioned ten blank terminals in the office in one batch, at 14–25 seconds of script time each after network and debugging setup; package and device-policy checks passed after reboot on both terminals I sampled.

## Update without cutting a scan short

The kiosk downloads and stages an Android update while shoppers keep scanning. Immediately before committing the package, it checks again that the app is in focus and idle. In an office rehearsal, seven physical scans succeeded during a 125-second download; after installation the kiosk regained focus about 1.7 seconds after commit, and three more scans succeeded.

The Windows service and the Android app ship independently. Before handover, I check the installer and package digests and verify the APK's application ID, version code and signer. On upgrade, the Windows installer stages the candidate and snapshots the event database; in an isolated Windows test, a failed activation restored the previous service and event database. Configuration database migrations and the external ERP sit outside that rollback.

## Read the production figures

The panel and its CSV export use the same summary, grouped by server receipt time on the Türkiye calendar. October recorded 3,257 scans; November added 3,688 by the 21 November 2026 cutoff. Of the 6,945, 6,938 came from terminals still registered at export and seven from a terminal removed earlier, which the report keeps in the fleet total. Store figures follow each terminal's assignment at export.

A match means the ERP returned the product; the kiosk then shows only its priced units. The 15.9 ms field mean times the API's price-source call across all recorded outcomes; network transit to the kiosk and screen drawing fall outside that timer. For a shopper-facing check, I matched Linux key events to recorded display frames for 110 physical scans in the office against a test price source: 107 showed the expected result, and the other three barcodes were already short at Linux input.
