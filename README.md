# WiFiKudi

Owner-approved nearby WiFi marketplace prototype for Nigeria.

Users find nearby hotspots, see price per 100MB, set a data/spending cap, connect through a captive portal, watch live usage, and pay only for measured data. Owners opt in, separate guest traffic from private devices, set price/limits, and earn payouts.

## Prototype
Static mobile-first web app with hotspot search/sort, demo live meter, exact-cost calculation, auto-stop cap and owner waitlist.

## Production architecture
- Compatible router/access point with guest SSID and client isolation
- Captive portal + RADIUS accounting (upload/download bytes)
- Paystack/Flutterwave wallet authorization and refunds/releases
- Owner KYC, payout ledger, tax/receipts
- Abuse controls: rate limits, session caps, content/legal compliance, fraud detection
- ISP terms review: resale/sharing must be permitted by the owner's broadband plan
- NCC/telecom legal review before public launch in Nigeria

## Non-negotiables
No connecting to private WiFi without owner consent. No password cracking/sharing. No hidden charges. Price, cap and live usage visible before and during session.

Built by Macdonald Akadonye.
