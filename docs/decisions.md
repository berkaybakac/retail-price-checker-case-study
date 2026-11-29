# Design decisions

## Resolve the store at the service

The same barcode can return different prices in two stores. I made each scan use the authenticated terminal's saved store assignment: the API takes the depot and price list from that assignment, never from the request. Setup confirms the assignment before saving it on the kiosk. My HTTP tests use a price source that records its inputs and check, for each device, which depot and list actually reached it.

## Let the latest scan own the screen

Two consecutive scans of the same item are two shopper actions. I removed time-based repeat suppression and the offline queue: a scan during an outage is not replayed later, so reconnecting can never bring back an earlier shopper's request. Cancellation alone leaves a race when a response is already on its way, so each response and each dismissal timer must also match the current scan ID. A regression test lets an obsolete response survive cancellation to prove that case.

## Keep the price available ahead of the count

Counting a scan brings a second database into a lookup, and even a handled write error can keep a shopper waiting while SQLite holds a lock. I moved receipt writes and event database initialization into the background; if the queue fills, the service drops the receipt, not the price. In local tests the service kept returning prices under a real SQLite writer lock, and retrying a receipt with the same event ID did not count it twice.

## Give an enrollment retry the same identity

A terminal can lose the setup reply after the server has already registered it. The kiosk saves a pending key before sending the request, so it retries against the same service with the same identity; the server keeps only a hash of the key. I verified the retry by discarding the first HTTPS reply after registration and checking the identity returned by the second request.
