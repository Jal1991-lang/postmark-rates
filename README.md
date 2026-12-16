# Postmark rate data

This repository hosts the reference rate data used by the Postmark UK postage calculator.

## Files

- `rates.json` — the rate dataset mirrored from the Postmark v1.0.3.2 tested source package.
- `manifest.json` — dataset version and SHA-256 checksum for integrity validation.

## Important

These are reference prices, not live carrier quotes. The dataset retains its own carrier-specific effective dates, verification dates and source URLs. Do not change prices or verification metadata without checking the relevant carrier's official published information.

The current Postmark v1.0.3.2 application does not yet check this repository or download updates. Repository hosting is being prepared for a future app release that adds a safe, optional update check.
