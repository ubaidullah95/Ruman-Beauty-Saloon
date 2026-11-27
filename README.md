# Ruman Beauty Parlor Website

Responsive multi-page website for Ruman Beauty Parlor. Frontend: semantic HTML, CSS, vanilla JavaScript. Backend: small Node.js 18+ API using the Resend email/contact API.

## Pages

- `index.html` — home
- `services.html` — services and starting-price information
- `about.html` — about the parlor
- `gallery.html` — gallery
- `contact.html` — booking request
- `404.html` — not-found page

## Features implemented

- **Site-wide search:** filters a small, curated index of services and pages and links directly to matching sections/pages. It runs in the browser and does not send search terms to a third party.
- **Booking request:** accessible required fields, browser and server validation, date validation, loading/disabled state, clear errors, hidden anti-bot field, request rate limiting, and a server email notification. A successful request means the email provider accepted the request—not that an appointment is confirmed.
- **Newsletter signup:** email validation, loading and error states, honeypot and server-side provider integration. A success response is shown only after Resend confirms the contact was created.
- **Responsive navigation:** mobile menu, active page indication and accessible search.

## Run the complete site locally

1. Install Node.js 18 or newer.
2. Copy `.env.example` to `.env` and set the environment variables described below. Keep `.env` private and out of source control.
3. Start the website and API:

   ```sh
   npm start
   ```

4. Open `http://localhost:3000`. The included Node server serves the website files and API from the same origin.

For a static-only preview, opening `index.html` works, but booking/newsletter submissions will show an honest service-unavailable message because no API is running.

## Backend / provider configuration

The backend uses Resend. Create a Resend account, verify a sender domain, create a newsletter audience, and set these **server environment variables**:

- `RESEND_API_KEY` — secret API key, server only
- `BOOKING_TO_EMAIL` — parlor inbox for booking inquiries
- `BOOKING_FROM_EMAIL` — sender address on your verified domain, e.g. `Ruman Beauty Parlor <booking@yourdomain.com>`
- `NEWSLETTER_AUDIENCE_ID` — Resend audience ID for newsletter contacts
- `PORT` — optional, defaults to `3000`

Do not put API keys or secrets in HTML, `script.js`, public environment variables, or the ZIP's deployed public folder. `.env.example` is only a template; create a private `.env` locally or configure environment variables in your hosting dashboard.

Booking API: `POST /api/booking` (JSON). Sends an inquiry notification email. The parlor must contact the customer to confirm the date/time.

Newsletter API: `POST /api/newsletter` (JSON). Adds the email to the configured Resend audience. Configure consent wording and any double-opt-in workflow in your email platform before launch if required by your policy/law.

Health check: `GET /api/health`.

## Deployment

Deploy the project to a Node-capable host, set the environment variables, and run `npm start`. The included server serves the frontend and `/api/*` from the same origin. If using a separate static host, configure a same-origin reverse proxy for `/api/*` to the Node API. Static-only hosting cannot run `server.js`; the forms will not submit successfully until the API is hosted.

Configure your host's custom not-found page to use `404.html`.

## Launch checklist

- Confirm the published phone/WhatsApp, address, opening hours and map link are accurate; they are currently populated with owner-provided details.
- Confirm service categories and exact prices; PKR 500 is the advertised starting price only.
- Replace stock photos with genuine salon photos and update alt text.
- Verify the sender domain and test a booking email and newsletter contact with consent.
- Check booking and newsletter responses on desktop and mobile.
- Add genuine customer reviews only with permission.


## Responsive and accessibility review (November 2026)

Shared responsive/accessibility refinements are in `styles.css` and `script.js`:
- Reflowed grids and image sizing for small phones, tablets, and desktop; min-width safeguards prevent grid/form children from forcing horizontal overflow.
- Search results stay within their search container; forms and controls expand to available width.
- Touch controls use a 44px minimum target, with 16px form text to avoid mobile browser focus zoom.
- Keyboard users get a skip link, visible focus outlines, Escape-to-close mobile navigation with focus returned to the menu button, and menu dismissal after link selection/outside click or switching to desktop width.
- Main content can receive focus after the skip link. Reduced-motion preferences are respected.
- The fixed mobile booking CTA is hidden on the contact page so it cannot cover booking form controls.
- No viewport maximum-scale/user-scalable restriction is used; users can zoom normally.

A headless browser preview was attempted in this environment, but browser navigation was blocked by the runtime administrator policy. Please manually inspect at 320px, 390px, 768px, and 1440px widths, including 200% zoom and keyboard-only navigation. Check the mobile menu open/close behavior, search result placement, service card/image crops, and the contact form's last field and submit button.

## Technical SEO and image performance

- Each public page has a distinct title and meta description, Open Graph and Twitter sharing metadata, one page-level H1, and descriptive image alt text. The 404 page is marked `noindex,follow` and is excluded from the sitemap.
- Homepage JSON-LD uses only confirmed brand facts (`BeautySalon`, name, Pakistan as service area, and the advertised PKR 500 starting price). The homepage structured data now includes the owner-provided telephone and postal address. Opening hours are displayed on the site; days of operation were not specified, so no weekday schedule is asserted.
- The production domain was supplied as `[domain]`, which is a placeholder. Canonical links and `og:url` are intentionally **not emitted yet**. `sitemap.xml` is an empty pending shell, and `robots.txt` includes a reminder rather than a fake Sitemap URL.
- When the production hostname is confirmed, set `SITE_URL=https://your-real-domain.tld` in the private server environment or `.env`, then run `npm run seo:build`. This generates self-referencing canonicals and `og:url` on the five public pages, fills `sitemap.xml` with absolute URLs, and adds the sitemap directive to `robots.txt`. Do not use a preview/staging hostname.
- Images use Unsplash's image CDN with responsive `srcset`, quality 75, `auto=format`, async decoding, explicit width/height attributes, and lazy loading for below-the-fold images. The main page hero image is eager and high priority. Replace placeholder stock images with salon-owned images before launch; for best control, export optimized AVIF/WebP files and update the sources.
- Performance improvements are implementation-level, not a measured Lighthouse score. No browser-based performance test was available in this environment. Measure Core Web Vitals/Lighthouse on the deployed site after replacing the stock images and configuring the domain.

## Automated QA

Run `npm test` with Node 18 or newer. The dependency-free test suite checks local routes and fragments, page metadata, image alt/dimensions, secret-pattern scans, security headers, booking/newsletter validation, request size/content type, rate limiting, and safe unconfigured-provider behavior. It starts the server with `QA_MODE=1`, so it does not read `.env` or send live email.
