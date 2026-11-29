# Butterfly — PWA (C$2/month or C$10/year)

Plain HTML/JS installable PWA. No build step.

## Run
    cd contest-app && python3 -m http.server 8080   # open http://localhost:8080
Install: Chrome/Edge "Install app" icon, or the Android Google Play app (Android-only release; no iOS build). Works offline after the first load (sw.js caches everything).

## Files
- index.html, app.js (all screens/logic), style.css
- contests.json: 298 links seeded from /workspace/newsletter/contest-links.csv (fields n,u,p,c,s,f,r)
- manifest.webmanifest, icon.svg, sw.js (bump `clw-v1` when you change files)
- Happy_Alley.mp3: "Happy Alley" Kevin MacLeod (incompetech.com), CC BY 4.0 https://creativecommons.org/licenses/by/4.0/ (music off by default)

## Modify
- Contests: regenerate contests.json from the CSV (see the python one-liner in the repo history) or edit it directly.
- Screens: the `V` object in app.js (onboarding, issue, library, track, subscribe, settings).
- Data is in localStorage key `clw`.

## Payments: Google Play Billing in the Android app; Stripe test checkout on the website
`billing.js` still uses the Digital Goods API and Payment Request API for Play products `monthly_2cad` (C$2/month) and `yearly_10cad` (C$10/year).
- **Inside the Android TWA** (Digital Goods API available, or `source=twa` / Android referrer): Play Billing is the only payment path. Stripe is never shown, per Play policy.
- **Plain browsers:** the Plan screen shows Subscribe buttons that open Stripe test Payment Links (monthly and yearly). These are test-mode URLs (`buy.stripe.com/test_...`) only. After payment, Stripe redirects back to this site with `?stripe=success&plan=...&session_id=...`. The app then unlocks the paid plan on this device and shows a clear note that server-side verification is still missing.
- **Before going live:** deploy a webhook (or similar) that verifies `checkout.session.completed` / `checkout.session.async_payment_succeeded`, switch the Payment Links to live keys only with an explicit yes, and do not rely on the local unlock. Stripe Tax is configured on the account but these test links do not enable automatic tax; there are no tax registrations yet, so GST/PST is not collected at checkout.
- **Do not merge this branch or put live keys on the site without that yes.**

## Deploy
Any static host. GitHub Pages: push to `main`, Settings > Pages > Deploy from branch `main` / root.
