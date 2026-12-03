# Operations

## Read the production figures

Live ERP lookups were reported by 12 October 2026. The 21 November 2026 export counted 6,945 retained API lookup outcomes by server receipt date through 16:26:41 Türkiye time (3,257 in October and 3,688 in November).

- **Outcome mix.** 6,196 product matches and 740 with no match (6,936 combined, 99.9%). Nine were classified as source unavailable, all in October. A matched product can have no priced units.
- **Terminals.** Three registered terminals with two store assignments at export logged 68 outcomes that day. They accounted for 6,938 over the full window. A removed terminal logged seven. The design targets up to 30 terminals.
- **Timing.** The API’s price-source call averaged 15.9 ms across all 6,945 outcomes. The timer excludes network transit between the kiosk and API, as well as screen rendering.

## Provision the server and terminals

On a fresh install, the service starts so staff can configure its ERP connection in the web panel. The panel tests SQL before saving the connection string with Windows DPAPI. Failed saves preserve the existing configuration.

Provisioning makes the app device owner and permanent Home. Android lock-task keeps the terminal in the kiosk, which restarts after reboot.

## Update without cutting a scan short

Android stages updates while shoppers scan and checks focus and idle state before commit.

Windows and Android ship independently. I check digests and the APK ID, version code and signer. The Windows installer stages upgrades and snapshots the event database for rollback. Configuration migrations and ERP data stay outside rollback.

## Office verification

On 28 September 2026, 107 of 110 physical scans produced the expected result with a test price source. The other three barcodes arrived short at Linux input. Across the 107 successes, the 95th percentile from first key to matching recorded virtual-display frame was 195 ms.

In a separate Android rehearsal that day, seven scans succeeded during a 125-second download and three after installation. Focus returned about 1.7 seconds after commit.

On 2 October 2026 an isolated Windows rehearsal verified the previous release ID and HTTP 200 health after failed activation.

On 4 November 2026, each of ten blank office terminals took 14–25 seconds of script time after network and debugging setup. After reboot, package, device-owner and Home readback passed on two sampled terminals.
