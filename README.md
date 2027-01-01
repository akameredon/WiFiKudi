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

## Macdonald's clarified model (2027-01-01)
- Both WiFi owner and buyer use the WiFiKudi app.
- Buyer sees nearby available WiFi in-app, taps connect, pays a small amount, and usage is calculated as they consume.
- Buyer never receives owner's WiFi password; connection is provisioned by app/router technology.
- Owner also has app/account details in system; after session ends, platform transfers owner's earnings and keeps commission.
- Positioning: normal hotspot sharing, but safely extended from friends to strangers through identity, metering, escrow-like payment hold, ratings and auto-disconnect.
- Implementation note: holding customer funds and paying owners must run through a licensed payment partner (e.g. Paystack/Flutterwave split/escrow features where available), not an unlicensed company wallet. Phone-only hotspot metering/control is limited on iOS/Android; accurate version uses compatible router/access point, captive portal, RADIUS accounting, client isolation and auto-disconnect. App-only MVP can use vouchers/QR + VPN/device metering for pilots, with lower accuracy.

## Free map stack to use
MapLibre GL JS for basemap/3D, react-map-gl if React, deck.gl for heat/routes, supercluster for hotspot clustering, terra-draw for radius selection, Turf for distance/nearby, ngraph.path for routes, H3 for coverage hexagons, PMTiles for self-hosted tiles, Overture Maps for free place data. This avoids per-use map billing for pilot scale.
