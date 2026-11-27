# Ruman Beauty Parlor — Deployment & Launch Guide

This guide is written for the supplied project as inspected on 27 November 2026.

## Current status

- Automated QA: **34 passed, 0 failed** on Node.js 22.16.0.
- The app is a multi-page HTML/CSS/JavaScript site with a Node.js HTTP server and two API endpoints.
- It is **deployment-prepared, not deployed and not live**. No hosting account, Git repository, domain, DNS zone, or Resend account was connected during preparation.
- The booking and newsletter endpoints intentionally return a service-unavailable response until their Resend settings are configured.
- The gallery and other pages still use stock/placeholder imagery. Replace these with approved real salon photos before launch.
- Confirm all published contact details, opening hours, address, map link, service names and prices with the owner before publishing.

## Recommended host: Render Web Service

Use a **Web Service**, not a Static Site. This project needs its Node.js server for `/api/booking`, `/api/newsletter`, and `/api/health`. Render provides a public `onrender.com` address and supports custom domains and managed HTTPS.

For a business website, choose a paid always-on instance if the budget allows. Render's Free web services can spin down after 15 minutes without traffic, so the first visit after inactivity can be delayed. A free instance is suitable for a trial, not the best customer-facing experience.

Official references:
- Render first deploy: https://render.com/docs/your-first-deploy
- Render web services: https://render.com/docs/web-services
- Environment variables: https://render.com/docs/configure-environment-variables
- Custom domains: https://render.com/docs/custom-domains
- TLS/HTTPS: https://render.com/docs/tls
- Deploys and rollback: https://render.com/docs/deploys

## A. Free Render trial and automatic service setup

The requested first-launch option is Render's free `onrender.com` subdomain and Free web-service instance. The included `render.yaml` preconfigures a Node web service named `ruman-beauty-parlor`, the `npm install` build command, `npm start` start command, automatic deploys, and `/api/health` health checks. Render assigns the actual `onrender.com` URL after service creation; the name may need a suffix if already taken.

1. Extract the supplied ZIP.
2. Open the `ruman-beauty-parlor` folder and confirm `render.yaml` is beside `package.json` and `server.js`.
3. Follow the Git repository steps below, then in Render choose **New → Blueprint** (or create a Web Service and enter the same settings manually).
4. Select the repository containing `render.yaml`, review the detected service, and apply it. Choose the **Free** plan if Render asks.
5. After the first deploy succeeds, copy the exact public URL shown in the Render dashboard. Do not assume the example service name guarantees that exact URL.

**Free-plan caveats:** Render Free web services sleep after 15 minutes without inbound traffic; the first visit after sleeping can take about a minute to wake. The free filesystem is ephemeral, and Render may restart the service. Free is suitable for preview/testing, not a dependable customer-facing booking service. The app's booking and newsletter forms will deliberately report that they are not configured until the Resend variables below are added. While a Free service is asleep, Render may return a default `robots.txt` that disallows crawling, so do not treat the temporary free deployment as a finished SEO launch.

## A. Prepare your Git repository

1. Extract the supplied ZIP.
2. Create a **private** GitHub repository, for example `ruman-beauty-parlor`.
3. Upload the *contents* of the `ruman-beauty-parlor` folder to the repository root. The root should contain `package.json`, `server.js`, `index.html`, and the other site files.
4. Confirm `.gitignore` is present. It excludes `.env` and `node_modules/`.
5. Do not upload `.env`, API keys, passwords, or real credentials. `.env.example` is a template only.
6. Commit the initial version with a message such as `Initial launch candidate`.

If using Git locally:

```bash
git init
git add .
git status
# Confirm .env is NOT listed.
git commit -m "Initial launch candidate"
git branch -M main
git remote add origin YOUR_PRIVATE_GITHUB_REPOSITORY_URL
git push -u origin main
```

Replace the repository URL locally; do not paste credentials into source files.

## B. Create the Render service

1. Sign in at https://dashboard.render.com/.
2. Connect GitHub and grant access only to the private repository containing this site.
3. Choose **New → Web Service** and select the repository.
4. Configure:

| Setting | Value |
|---|---|
| Name | `ruman-beauty-parlor` (or another available name) |
| Runtime | Node |
| Branch | `main` |
| Root Directory | Leave blank if the project files are at repository root |
| Build Command (first deployment) | `npm install` |
| Start Command | `npm start` |
| Health Check Path | `/api/health` |
| Region | Choose the region closest to the main customer base, if available |
| Instance | Paid always-on for production; Free for a temporary trial only |

5. Deploy. Wait for a successful deployment and open the generated Render URL.
6. Confirm the home page loads and `https://YOUR-SERVICE.onrender.com/api/health` returns JSON containing `"ok": true`.

The server listens on the platform-provided `PORT` and binds to `0.0.0.0`.

## C. Configure private environment variables

In Render, open the service → **Environment** → add the following keys. Enter real values only in the private dashboard, never in Git, HTML, JavaScript, screenshots, or this guide.

| Key | Purpose | Required? |
|---|---|---|
| `RESEND_API_KEY` | Secret Resend API key used only by the Node server | Yes, for both forms |
| `BOOKING_TO_EMAIL` | Inbox that receives appointment requests | Yes, for booking |
| `BOOKING_FROM_EMAIL` | Sender on a domain verified with Resend, e.g. `Ruman Beauty Parlor <booking@your-domain.tld>` | Yes, for booking |
| `NEWSLETTER_AUDIENCE_ID` | Resend audience identifier for newsletter signups | Yes, for newsletter |
| `SITE_URL` | Final public HTTPS origin, e.g. `https://your-domain.tld` | Required for production SEO generation |
| `PORT` | HTTP port | Do not set manually on Render; the platform supplies it |

Before adding these values:
1. Create a Resend account.
2. Verify a sender domain in Resend and publish the DNS records Resend asks for.
3. Create a newsletter audience and copy its audience ID.
4. Create a restricted API key suitable for sending the booking email and managing audience contacts.
5. Decide who monitors the booking inbox and how quickly customers will be contacted.

Use Render's environment-variable editor. Choose its save-and-deploy option after adding or changing values. Never expose the API key through a browser-side `NEXT_PUBLIC_`/public variable. This project reads the secret in `server.js` only.

## D. Connect the custom domain

You need to own or register the domain first. The exact DNS records depend on the domain provider and the values Render displays.

1. In Render → your service → **Settings → Custom Domains**, add your chosen domain (for example `your-domain.tld`).
2. Also add the `www` version if you want both hostnames to work.
3. At your registrar/DNS provider, create the records Render specifies. Commonly:
   - `www` uses a CNAME pointing to the exact `YOUR-SERVICE.onrender.com` hostname shown by Render.
   - The root/apex domain uses the A/ALIAS/ANAME or flattened CNAME method supported by your DNS provider and specified by Render.
4. Remove conflicting old records, especially stale `AAAA` records, as Render's current domain guidance requires.
5. Return to Render and click **Verify**. DNS propagation may take time.
6. Choose one primary hostname (root or `www`) and check that the other redirects to it.

Do not copy example DNS values blindly. Use the live instructions in your Render dashboard and your DNS provider's documentation.

## E. Enable HTTPS and generate production SEO URLs

Render provisions and renews TLS certificates for verified custom domains and redirects HTTP to HTTPS automatically.

After the domain is verified and the HTTPS URL loads:

1. Set `SITE_URL` to the exact canonical HTTPS origin, with no path, query, or trailing slash. Example format: `https://your-domain.tld`.
2. Change the Render Build Command to:

```bash
npm install && npm run seo:build
```

3. Save and deploy.
4. Check all five public pages for canonical links and Open Graph URLs.
5. Open `/sitemap.xml` and `/robots.txt`. The sitemap should list the five public pages, and robots.txt should reference the sitemap URL.

Do not set `SITE_URL` to a made-up domain, local address, or temporary preview URL. The SEO generator intentionally refuses placeholders and non-HTTPS URLs.

## F. Live launch test checklist

Perform these tests on the final HTTPS domain, on desktop and a real phone:

- [ ] Homepage, Services, About, Gallery and Contact load.
- [ ] Navigation, mobile menu, search, footer links and WhatsApp/map links work.
- [ ] No broken images; replace stock imagery with approved salon-owned photos.
- [ ] Check at narrow mobile width, tablet and desktop; test keyboard navigation and 200% zoom.
- [ ] `/api/health` returns `{"ok":true}`.
- [ ] Submit a real booking test using an agreed test contact; confirm the email reaches `BOOKING_TO_EMAIL`.
- [ ] Confirm the response says the request was sent, but does not imply an appointment is confirmed. The business must contact the customer to confirm availability.
- [ ] Submit a newsletter test only with explicit consent; confirm the contact appears in the correct Resend audience.
- [ ] Test invalid phone, invalid email, past date and empty required fields.
- [ ] Confirm no API key or private environment value appears in page source or browser developer tools.
- [ ] Test both root and `www` domain variants, HTTPS, and HTTP-to-HTTPS redirect.
- [ ] Check `/sitemap.xml`, `/robots.txt`, and the custom 404 page.
- [ ] Run a Lighthouse/PageSpeed check after real photos are added. No Lighthouse score has been measured as part of this preparation.

Do not use real customer personal data for test submissions without permission. Delete test contacts where appropriate.

## G. Updating website content

For routine content changes:
1. Edit the relevant HTML page (`index.html`, `services.html`, `about.html`, `gallery.html`, or `contact.html`).
2. Edit `styles.css` for visual changes and `script.js` for browser behavior.
3. Optimize new images (prefer WebP/AVIF), add accurate alt text, and keep width/height attributes.
4. Run `npm test` locally using Node.js 18 or newer.
5. Review the change locally with `npm start`.
6. Commit and push to the connected branch. Render will deploy the new commit automatically if auto-deploy is enabled.
7. Check the deployment logs and repeat the live test checklist for the changed features.

For changes to booking or newsletter behavior, also inspect `server.js` and test the API. Do not put secrets in `script.js` or HTML.

## H. Back up and restore a previous version

Before a significant update:
- Keep the Git repository private and commit every known-good release.
- Create a release tag, for example `git tag launch-v1 && git push origin launch-v1`.
- Keep a copy of the original ZIP and any approved original photos outside the live server.

If an update breaks the site:
1. Open Render → service → **Deploys**.
2. Find the last known-good successful deployment.
3. Use Render's **Rollback** action for that deployment (or redeploy the earlier commit).
4. Confirm the service is healthy and retest the broken page/API.
5. Fix the issue in Git, test it, then deploy the corrected commit.

A rollback restores application code to an earlier deployment; it does not automatically reverse external changes such as DNS edits, Resend settings, or content/data changes made in third-party services. Keep those changes documented separately.

## Remaining launch blockers / owner decisions

- [ ] Confirm the actual domain name and DNS provider.
- [ ] Create/connect the GitHub repository and Render account.
- [ ] Decide the hosting budget/instance plan.
- [ ] Configure Resend sender verification, API key, booking inbox and newsletter audience.
- [ ] Confirm business details and advertised service/pricing information.
- [ ] Replace stock/placeholder images with real, approved salon photographs.
- [ ] Complete browser/mobile manual testing and real email-delivery tests.

**Deployment-ready vs live:** the project passed its automated checks and has a documented deployment path. It is not live until a hosting service has successfully deployed it, the public URL is reachable, the domain/HTTPS are verified, and the live form/email tests pass.
