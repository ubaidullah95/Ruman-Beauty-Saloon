# Ruman Beauty Parlor — Launch QA report

**Run date:** 2026-11-27  
**Automated result after contact-detail update:** 34 passed, 0 failed  
**Test command:** `npm test` (Node 22.16.0; suite supports Node 18+)

## Passed checks

- Unique HTML IDs, local links and in-page fragments
- Page titles, meta descriptions, one H1 per page, shared script presence
- Image alt text and explicit width/height
- Placeholder URL link scan, credential-pattern scan, and absence of a private `.env`
- Booking/newsletter form presence, service query preselection, Pakistan-local date validation
- Keyboard menu Escape handling, visible focus CSS, reduced-motion CSS, active navigation states
- Server startup in isolated `QA_MODE`; health and page routes; HEAD; custom 404
- `robots.txt` and `sitemap.xml` response types; private dotfile access blocked
- Security headers; request body size and JSON content type; invalid/impossible/past booking dates
- Booking/newsletter validation and safe 503 behavior while provider credentials are absent
- Honeypot, malformed JSON, unknown API endpoint, and rate-limit behavior

## Owner-provided contact details added

- Phone and WhatsApp: 03119200272 (WhatsApp click-to-chat uses the international format).
- Address: Haji Korona, Ma Sha Allah Mohala, Baghdada Mardan.
- Opening hours displayed: 6:00 AM–10:00 PM (days of operation not specified).
- Added the supplied Google Maps directions link to the contact page.

## Fixed during QA

- Replaced the earlier temporary directions link with the owner-provided Google Maps URL.
- Changed the honeypot response so it never returns a success status for an unprocessed submission.
- Added server-side JSON content-type enforcement and security headers.
- Booking date minimum and server validation now use `Asia/Karachi`.
- Service-card query parameters now preselect the requested service in the booking form.
- Replaced contact-detail prompts with the supplied phone, WhatsApp, address, hours and directions link.

## Not verified in this environment

- Visual browser inspection at phone/tablet/desktop widths: Chromium headless timed out during startup/render and emitted zygote/DBus environment errors. No viewport screenshot or computed-overflow result is claimed.
- Browser console errors, actual keyboard interaction in a rendered browser, and 200%/400% zoom behavior were not directly tested.
- External Unsplash image and Google Fonts delivery: outbound DNS resolution failed in the test environment.
- Successful live booking email/newsletter provider integration: credentials were intentionally absent; valid submissions correctly returned 503 in QA mode.

## Launch blockers / owner configuration

- Owner should verify the contact details and specify days of operation if the opening schedule varies.
- Configure Resend credentials and audience ID in a private `.env`.
- Replace illustrative stock photos with genuine parlor images.
- Confirm production domain, then run `npm run seo:build` and publish the generated canonical tags and sitemap.
- After deployment, test the live site in real mobile/tablet/desktop browsers and run Lighthouse / Search Console.
