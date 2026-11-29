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

## Payments: Google Play Billing in the Android app; Stripe web checkout on the website
`billing.js` still uses the Digital Goods API and Payment Request API for Play products `monthly_2cad` (C$2/month) and `yearly_10cad` (C$10/year).
- **Inside the Android TWA** (Digital Goods API available, or `source=twa` / Android referrer): Play Billing is the only payment path. Stripe is never shown, per Play policy.
- **Plain browsers:** the Plan screen shows Subscribe buttons that open live Stripe Payment Links (monthly C$2 and yearly C$10). After payment, Stripe redirects back to this site with `?stripe=success&plan=...&session_id=...`. The app then unlocks the paid plan on this device and shows a clear note that server-side verification is still missing.
- **Still required:** deploy a webhook that verifies `checkout.session.completed` / `checkout.session.async_payment_succeeded`. Do not rely on the local unlock alone. Stripe Tax is configured on the account but these Payment Links have automatic tax off; there are no tax registrations yet, so GST/PST is not collected at checkout.

## Deploy
Any static host. GitHub Pages: push to `main`, Settings > Pages > Deploy from branch `main` / root.
