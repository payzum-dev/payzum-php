# Changelog

All notable changes to the Payzum PHP SDK are documented here.
This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.1] — 2026-12-02

### Fixed
- Webhook deduplication now uses the event id **inside the signed body**.
  `x-payzum-event-id` is not covered by the HMAC, so a captured delivery could
  be replayed inside the 10-minute window with a fresh header value, and an
  integration that deduplicated on it would fulfil the order again each time.
  The verifier rejects a delivery whose header disagrees with the signed id;
  `eventIdFromPayload()` returns the value the signature actually protects.
  Applies to payment IPNs and mass payouts (the coinpayments payload carries
  `ipn_id` in the form body).

### Added
- `Verifier::eventIdFromPayload()` and the header/body cross-check, with tests
  for both webhook families.
