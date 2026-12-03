# Design decisions

See [pricing architecture](architecture.md#from-barcode-to-store) for the lookup flow.

## Resolve the store at the service

The same barcode can cost different amounts in two stores. The API takes the depot and price list from the authenticated terminal’s saved assignment. During tablet setup, staff can select an initial store. HTTP tests verify both arguments at the price source.

## Let the latest scan own the screen

Each scan starts a live request, including repeats. I removed repeat suppression and offline replay. An older response can outlive cancellation, so both responses and dismissal timers must match the current scan ID. A regression test lets an old response survive cancellation.

## Keep the price available ahead of the count

I moved usage writes and initialization to a background worker. A full queue drops receipts. A test holds a real SQLite writer lock while prices return. Reusing an event ID leaves a single receipt.

## Give an enrollment retry the same identity

After a lost reply, repeating setup at the same server reuses the kiosk’s encrypted pending key. The server stores its hash. In an HTTPS rehearsal, the first reply was discarded. A second enrollment request with the same key returned the original terminal identity.
