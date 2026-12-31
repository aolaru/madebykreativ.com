# madebykreativ.com

Astro-based static site for the Kreativ ecosystem.

## Live site

- https://madebykreativ.com

## Contents

- `src/layouts` - shared page layout
- `src/components` - shared site components
- `src/pages` - Astro pages that build to the current `.html` routes
- `public/style.css` - shared site styles
- `public/site.js` - shared behavior for theme, footer year, and analytics events
- `public/` - static assets, icons, social images, `robots.txt`, and `CNAME`
- `src/data/assets.ts` - content-versioned shared stylesheet and script URLs; a
  content change gets a new cache key without disabling browser or CDN caching.
- `public/_redirects` - permanent redirect rules for redirect-capable static hosts such as Cloudflare Pages
- `scripts/check-built-site.mjs` - production artifact checks for required routes, assets, canonicals, sitemap entries, and the custom domain
- `astro.config.mjs` - Astro configuration
- `package.json` - local scripts and Astro dependency

## Local preview

Use Node.js 24 and install the locked dependencies:

```bash
nvm use
npm ci
npm run dev
```

Build the production output with:

```bash
npm run build
```

Run the complete production quality gate with:

```bash
npm run check
```

The same check runs for pull requests and before every GitHub Pages deployment.

Browser checks use the same pinned Playwright Chromium locally and in CI.
Install it once with `npx playwright install --only-shell chromium`.
An explicit `PLAYWRIGHT_CHANNEL=chrome` override can use a system Chrome instead.
Install Firefox/WebKit with `npx playwright install firefox webkit` and run the
optional local `npm run validate:cross-browser` for the additional smoke suite.
They visit every generated non-redirect page at mobile and desktop widths, check
light/dark accessibility with axe, and verify images, comparison prices, Updates
filtering, attribution, and free-package SHA-256 hashes. A focused Firefox/WebKit
suite also covers keyboard navigation, sharing, update history, app support and
narrow mobile layouts. CI installs all three engines and runs both scripts.

`npm run validate:performance` starts an isolated local production preview and
runs mobile Lighthouse budgets on six current routes. Results are saved in
`.lighthouse/` and retained as CI artifacts. `lighthouse.config.mjs` owns the routes
and thresholds. Performance checks run after browser tests, not concurrently.

## Releases And Updates

`src/data/productReleases.json` records verified package versions, PDF versions,
page/field counts, file counts, preview dimensions, and free-package hashes.
Import an approved release with `python3 scripts/sync-product-assets.py SOURCE_ROOT`
(requires Pillow, pypdf, and Poppler's `pdftoppm`). Review the product copy and preview
page selections when changing versions. The importer publishes only the two free
ZIPs and selected preview pages, never complete paid packages. Legacy free ZIP URLs
serve the same current content as their versioned replacements.

News announcements and website change records share `/updates/`. Existing
`/news/<slug>/` articles keep their addresses; `/news/`, `news.html`, and `posts.html`
forward to Updates. Both RSS addresses serve the combined archive with stable GUIDs.
The sitemap and article modification metadata use source Git history; CI checks
out full history. An explicit article `modifiedDate` can override that history.
Unknown dates are omitted rather than guessed or replaced with the build date.

## Storefront Health And Attribution

`npm run validate:storefronts` checks all six public Gumroad listings with bounded
timeouts and retries, including their published state, base EUR prices and release
specifications. `src/data/storefronts.json` supplies the base prices used by both
the website and monitor. It reads Gumroad's product currency and minor-unit price,
not its converted buyer-currency display. Google Play links from the source catalogue
are checked too. Private delivered files and purchase transactions are not tested.

The weekly/manual Storefront Health action also runs `npm run validate:production`
to check live pages, XML feeds, HTTP redirection and both HTTPS hostnames. Deploy
smoke checks verify both hostnames, including a real `301` from `www` that preserves
the path and query string. The independent weekly/manual monitor also passes
`--redirects` to check every legacy URL over HTTP and HTTPS. External store outages
do not block deployment.

Gumroad CTAs carry anonymous `utm_source`, `utm_medium`, `utm_campaign`, and
page/position `utm_content` labels. Plausible counts **Product CTA Click** events;
these are not purchases. Evaluate checkout outcomes in Gumroad's own sales and
referrer reporting, where available. No buyer identity is sent to site analytics,
and no cross-domain revenue integration is configured. Production analytics are
disabled on localhost and respect browser GPC/Do Not Track signals.

Google Play links include an encoded Install Referrer campaign. Plausible records
**App Store Click** with the package ID, page and placement, never support-form
contents. These are outbound clicks, not installs or purchases; use Play Console
acquisition and conversion reports for downstream results. Share events contain
only the canonical page URL, with arbitrary query strings and fragments removed.
Displaying custom events in Plausible requires the matching custom goal in that
account; repository tests do not verify dashboard configuration. Google Play
referrer attribution works independently of that optional reporting dashboard.

## Web Assets And App Support

The Apps catalogue includes Kreativ Fancy Text, PhotoFeather, ShareSafe, Northlight, PaperBuild and Kreativ Font.
Their published store and privacy links are defined in `src/data/apps.ts`.
Official store artwork provenance is recorded in each `public/apps/*/source.json`.
Run `npm run assets:web` to regenerate responsive WebP screenshots and app social
images from the originals. `npm run assets:web -- --refresh-stores` also downloads
the current official store artwork; review the resulting screenshots and update
their dimensions in the catalogue when needed. The existing real Northlight
capture is preserved. Project reference screenshots were refreshed October 17,
2026. The public bundle workspace image is a read-only crop of the actual v2.2
master dashboard, not a full paid-workbook download or a customer result.

App support at `/apps/support/` composes an email locally. Reports are not uploaded,
saved in browser storage, or sent to analytics. Without JavaScript the page offers
a direct support email link.

## Asset Caching

Shared CSS and JavaScript entry points use SHA-256 content versions in their URLs.
This prevents cached pre-deployment styles from breaking new pages. Keep using
`versionedPublicAsset()` in the shared layout. `npm run validate:assets` tests the
cache checks, artifact validation checks every generated HTML page, and the
production smoke test verifies the exact referenced asset contents without adding
cache-busting parameters. The Services browser checks also simulate stale,
unversioned assets and assert that portfolio images stay inside their grid.

## Development And QA Services

Kreativ Tools is active and maintained by Andrei again as of November 11, 2026.
Kreativ Auto is paused; Findsera and News Ledger remain contributor handoffs.
Current project lists come from `src/data/site.ts`; historical announcements keep
their original context.

Public contact links use `PublicEmail.astro`, which emits Cloudflare's scoped
`<!--email_off-->` exemption markers around the public business email only.
Keep these markers in generated HTML so links work without JavaScript. Artifact
checks enforce the markers, and production checks require a direct public mailto
link rather than accepting a rewritten email-protection page. No zone-wide
Cloudflare setting is changed.

Services are the primary homepage offer. Books remain under Resources; the app,
website and product catalogues are retained. `src/data/engagements.ts` owns three
starting packages and the two focused service pages. Existing prices are reused;
the owner should review the proposed deliverables and exclusions before publishing.

`src/data/caseStudies.ts` owns independent-work case studies and the downloadable
sample QA finding. The QA example records the real November 11, 2026 cache issue,
its fix and public source evidence, not a new client audit or a certification.
WordPress product statements are based on the official listing and release history.

The contact form posts to the isolated Cloudflare Worker at `/api/inquiry`.
GitHub Pages remains the static website host. Native no-JavaScript submissions
receive an HTML confirmation; JavaScript submissions receive an inline result.
The local email-draft and copy alternatives remain available, including on
delivery failures. No brief is saved in browser storage or a website database.
Inquiry analytics contain only fixed source/package labels, never names, email
addresses, budgets, deadlines, links, brief text or reference IDs. **Inquiry
Accepted** means the email provider accepted the message, not a signed contract
or completed sale. Copy icons are from Lucide; the license is retained in
`public/icons/lucide-license.txt`.

Service preparation articles use the optional `service` field in the news collection
to link back to the relevant offer, and automatically appear in Updates and both RSS
feeds. New service and case-study routes are included in sitemap and release checks.

`/services/` introduces selected, fixed-scope development and QA work without
replacing the product catalogue. Homepage, About, Contact, primary navigation and
footer link to it. The contributor handoff projects retain their existing status.

- `src/data/services.ts` owns services, indicative EUR starting prices, the project
  inquiry email, professional capabilities, selected independent work and Service
  structured data. Experience and prices come from the owner's supplied brief;
  review them before publication. No client endorsements or commissioned work are
  claimed, and no confidential employer project information is included.
- `src/pages/services.astro`, `src/components/QuoteLink.astro` and
  `src/components/ServiceWorkCard.astro` render the page and reusable elements.
- Primary service actions share the Contact form. Direct business-email links
  remain a fallback, but are no longer the main quote action.
- Existing app and website images are reused. Official WordPress screenshots and
  Chrome extension icons are stored in `public/services/work/`; their source URLs
  and verification dates are in `public/services/sources.json`. The hero and social
  image contain real product captures, not invented interface or customer results.
- `npm run assets:services` regenerates the hero/social assets from the local
  captures. Add `-- --refresh` to refresh the four official portfolio images.
- `npm run validate:portfolio` checks all eight public portfolio destinations and
  their project titles. It is an on-demand external check, not a deployment gate.
- `tests/services.spec.mjs` covers pricing, metadata, quote destinations, no-JS
  access, retained products/handoffs, responsive layout and both theme contrasts.
  The focused Firefox/WebKit suite includes navigation and Services journeys.
  Lighthouse includes `/services/`, and artifact/production checks require it.

The public API demonstration in `examples/api-automation/` uses Java, RestAssured
and JUnit with a synthetic, isolated loopback fixture. Its ten checks include
negative paths and an assertion that rejects a deliberate contract fault. Run
`mvn -B -ntp verify` in that folder, then `node scripts/prepare-api-demo-report.mjs`
to update its source-hashed snapshot. `npm run validate:api-demo` rejects stale
evidence. The separate API Automation Demo workflow publishes Surefire reports.
No employer or client code is included. The test-report image is a capture of the
actual recorded results, not an invented customer result.

### Inquiry Worker

`infrastructure/inquiries/handler.mjs` owns validation, bounded body reading,
origin checks, honeypot rejection, per-client rate limiting and delivery errors.
`worker.mjs` adapts Cloudflare's native EmailMessage API. MIMEText supplies MIME
encoding; the browser build runs without Node compatibility flags. The recipient
is a **private** `DESTINATION_EMAIL` runtime variable in Cloudflare, never source
code, a browser setting or a user-supplied form field. It must be an existing
verified destination. Bind `INQUIRY_EMAIL` and `INQUIRY_LIMIT` as shown in
`wrangler.jsonc`; the limiter namespace is account-unique, with 3 requests per
60 seconds per hashed network address at each Cloudflare location. This is an
approximate abuse limit, not a global guarantee or a replacement for monitoring.

Run `npm run validate:inquiries` and `npm run build:inquiries` before deploying.
The generated `bundle.mjs` is ignored and can replace the dashboard Worker source.
Alternatively, an authenticated maintainer can use Wrangler with the checked-in
configuration. Keep the recipient configured privately and preserve it on deploy.
The Pages workflow does **not** deploy or change this Worker. Future Worker
updates require a separate deployment. The only production route is
`madebykreativ.com/api/inquiry*`; do not route the whole website to this Worker.
GET `/api/inquiry` returns readiness without sending mail. Do not probe POST
repeatedly on production: use the unit/browser mocks, then one clearly marked
synthetic delivery check to the owner's existing inbox when authorized.

### Inquiry Inbox Routing

On November 13, 2026, the owner approved a recipient-side Gmail rule matching
all four criteria: sender `info@madebykreativ.com`, the existing private verified
destination, subject containing `Website inquiry`, and body phrase
`Website project inquiry`. Matching messages receive the `Project Inquiries`
label, stay out of Spam, are marked important and categorized as Primary. The
rule does not archive, delete, forward or mark messages as read. Other mail,
including direct customer emails outside this form, keeps normal filtering.

Preserve these fixed sender, subject and body-prefix values in the Worker. If
they or the destination change, update and test the recipient's rule as well.
This narrow convenience rule is not proof of sender identity: forged messages
matching its criteria could also bypass spam classification. Keep server-side
validation and rate limits enabled; do not replace it with a domain-wide allowlist.

The domain publishes SPF, DKIM and non-enforcing DMARC (`v=DMARC1; p=none`).
SPF, domain-aligned DKIM and DMARC passed the delivery checks. Authentication and a
recipient rule do not guarantee provider availability or delivery of every
future message. Verify new delivery tests in the mailbox, not just the form's
confirmation, and never count synthetic tests as client leads or revenue.

### Outcome Reporting

`npm run leads -- report` shows received, qualified, proposal and paid stages by
source. Record **received** only after finding the email in the inbox, using its
random reference and fixed source/package labels:

```sh
npm run leads -- record REFERENCE --stage received --source services --service qa-audit
npm run leads -- record REFERENCE --stage qualified
npm run leads -- record REFERENCE --stage proposal
npm run leads -- record REFERENCE --stage paid --amount 490
npm run leads -- report
```

The local register is `.private/leads.json`, excluded from Git and never included
in the site build or analytics. It contains references and stage history, not
client names, email addresses or briefs. It starts empty; no inquiries, sales or
revenue are invented. Keep correspondence and commercial records in the business
inbox or the owner's existing business systems. Add the **Inquiry Accepted** goal
to the Plausible account if it is not already configured; dashboard goals are not
configured by source code or claimed as verified by repository tests.

Run `npm run assets:client` to regenerate compact app artwork, 300px covers and
WordPress previews. The first Apps screenshot loads eagerly; other images remain
lazy. Linkinator's scoped `glob` override selects the patched 14.x API until its
upstream range catches up. Local link validation exercises it; do not use the
audit tool's suggested breaking downgrade. Dependabot proposes compatible updates
weekly; deployment checks block high-severity advisories and use bounded job times.
The scoped `css-select` override temporarily uses `domutils` 4.1.2 or newer to
avoid the high-severity advisories in 3.x. This crosses its declared major-version
range; the SVG selector optimization regression test covers the site's build use,
not every possible selector. Remove the override when upstream supports a patched
version and re-run the build and browser checks. Moderate build-tool advisories
in `css-what` and `glob` remain; monitor upstream rather than forcing a downgrade.

## Redirects

GitHub Pages is still the static origin and deployment target. GitHub's certificate
for `www` was activated and its HTTPS `301` verified on October 18, 2026. The `www`
CNAME points to `aolaru.github.io`; the canonical hostname remains `madebykreativ.com`.
Keep GitHub's HTTPS enforcement enabled.

Cloudflare's free DNS/proxy setup was activated October 18, 2026, using
`ken.ns.cloudflare.com` and `mary.ns.cloudflare.com`. Its Universal SSL certificate
is active, and the four apex A records and `www` CNAME are proxied. Cloudflare is
configured for **Full (Strict)** origin TLS,
Always Use HTTPS, and TLS 1.2 minimum. Never use Flexible mode or disable certificate
validation as a workaround. The `info@` forward was recreated in Cloudflare Email
Routing with the same verified destination. Mail uses Cloudflare's three MX records
and its SPF/DKIM records. The Google verification TXT and Domain Connect TXT were
preserved. Do not remove the original WordPress forward while older DNS caches
still use it. Old resolver caches may temporarily serve GitHub directly during
nameserver propagation, so keep the compatibility pages intact.

`public/_redirects` is the source of truth for legacy routes. Run
`npm run redirects:export` to regenerate `infrastructure/cloudflare-redirects.csv`,
then import it into the Cloudflare Bulk Redirect List `madebykreativ_legacy_urls`.
The enabled rule is **Made by Kreativ legacy URLs**. It covers 14 exact paths on
both hostnames (28 entries), including slashless legacy URLs. It preserves query
strings and does not match other subdomains or descendants such as `/news/<slug>/`.
The CSV has no header, per Cloudflare's import format.

`npm run validate:redirects` tests the manifest and detects a stale CSV. Run
`npm run validate:production -- --redirects` to require one-hop HTTP `301` responses
and preserved queries for all 28 legacy URLs over both HTTP and HTTPS (56 checks).
All 56 were verified directly against Cloudflare's edge with certificate validation
on October 18, 2026. Ordinary DNS-based checks also depend on resolver propagation.
Static `noindex` compatibility pages remain as a fallback for direct origin access;
they are not a substitute for the edge redirects. If Cloudflare HTTPS breaks,
temporarily set only the four apex A records and the `www` CNAME to DNS only.
Keep the Cloudflare nameservers and email records intact to avoid disrupting mail.
