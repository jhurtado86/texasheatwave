# CLAUDE.md — Texas Heatwave AC and Heating

> Client build, populated from the intake handover (July 4, 2026) on the Nexor template
> skeleton. This file is the SINGLE SOURCE OF TRUTH for Claude Code. Claude Code reads ONLY
> this file + `SEO-CONTENT-PROMPT.md` — it does NOT read WORKFLOW.md or the SOP. Every builder
> rule therefore lives here. `[NEEDS INPUT]` = confirm with client, never invent. Items flagged
> `[NEEDS INPUT]` are not build blockers unless called out under Blockers.

## ⚠ READ FIRST — THIS IS A TWO-LOCATION BUILD (differs from the template)

The Nexor template assumes **one physical location + six `/areas/` city pages**. This client is
**one unified brand with TWO physical locations** (Harlingen, TX and Houston, TX). Wherever the
template assumes a single NAP, a single homepage LocalBusiness, or an `/areas/` city tree, that
assumption changes. Deviations are flagged inline below as **⚠ TWO-LOCATION DEVIATION**. Headline:

- **Root homepage (`/`) is brand-level and carries NO single NAP** — no LocalBusiness with one
  street address.
- **Two location hub pages** (`/harlingen/`, `/houston/`), each a full mini-homepage with its
  OWN LocalBusiness schema, OWN NAP block, OWN embedded map, and OWN GMB "website" field.
- **Satellite city pages live at flat root-level slugs** (`/katy/`, not `/areas/katy.html`), each
  referencing its HUB's LocalBusiness `@id`, not the root.

### FIRST ACTION IN CLAUDE CODE (before any build, no edits)
Recon completed July 4, 2026. Confirmed truth of the cloned repo:
- **Repo:** `jhurtado86/texasheatwave` (dedicated client repo, not nexor-template). Clean tree
  on `main`. `serve.mjs` + `screenshot.mjs` present in root.
- **Template ships FLAT `.html` files:** `index.html`, `about.html`, `thank-you.html`,
  `services/service-one.html … service-six.html`, `areas/city-one.html … city-six.html`,
  `robots.txt`, `sitemap.xml`. No `contact.html` (correct).
- **DONE (commits `6c75bf2` restructure, `eeba942` serve.mjs, `e3aa499` asset removal):**
  converted to DIRECTORY-STYLE URLs — every page is `folder/index.html` at a trailing-slash URL
  (`/harlingen/`, `/services/ac-repair/`, `/san-benito/`). `serve.mjs` patched for directory
  resolution. Stale auto-glass assets removed. **Auto-glass grep = ZERO seeded copy** (the ~750
  "glass" hits were the Tailwind accent-color token `glass`/`--glass-*`, not auto-glass copy —
  rename that token to a brand-neutral name during the recolor). Page bodies remain pristine
  neutral placeholder. Internal links/canonicals/sitemap still point to old flat paths — rewrite
  during each page's content pass (a moved page updates filename + hrefs + nav/footer + schema +
  title/meta + breadcrumb together).
- **Logo: LANDED + palette LOCKED (July 4, 2026).** Files in `brand_assets/`:
  `texasheatwave-logo.png` (master, trimmed transparent), `texasheatwave-logo-nav.png` (186×180,
  for ~90px nav display @2x), `texasheatwave-logo-footer.png` (248×240, for ~120px footer @2x).
  Transparent PNG — sits on the navy nav/footer with no white box. It is a busy near-square Texas
  emblem: give it generous nav height (~88–96px); "AC & HEATING" banner text gets hard to read
  below ~80px. Verify legibility on navy in the screenshot pass. Palette extracted from the logo
  via Python — see Brand Palette (no longer approximate; values are final).

Reconcile the real tree to the Site Architecture below during the restructure step, then record
any remaining discrepancy here before writing page content.

## Business Identity

- **Business name — LOCKED (July 4, 2026). Client is NOT editing GMB, so names are handled
  per-surface:**
  - **Brand canonical (human-facing chrome): "Texas Heatwave AC and Heating"** — root wordmark,
    every `<title>` brand suffix, `og:site_name`, footer, and the root `Organization` schema
    `name`. Matches the domain and the Houston GMB. Uses **"and," not "&"** — never `&` in a
    machine-readable `name` (a logo may style an ampersand visually only).
  - **Per-location NAP + LocalBusiness `name` = each location's OWN GMB string (mirror exactly),
    because the two GMB listings differ and we are not changing them:**
    - `/harlingen/` NAP block + `HVACBusiness` `name` → **"Texas HeatWave A/C and Heating"**
    - `/houston/`  NAP block + `HVACBusiness` `name` → **"Texas Heatwave AC and Heating"**
  - **⚠ INTENTIONAL — do NOT "normalize" this in any audit/cleanup pass.** The Harlingen page
    will legitimately show its structured NAP/schema name ("...HeatWave A/C...") differently from
    its human-facing title suffix (brand canonical). Deliberate citation matching, not a typo.
    Pre-launch audit checks each location's NAP against ITS OWN GMB, not against each other.
  - Repo slug "Texas Heatwave" is a slug only, never used in copy.
- **Industry / trade:** HVAC — residential and commercial
- **Owner:** Miguel Ajpacaja (confirmed). Do not infer additional owners/roles from social.
- **Staff / other family / team:** [NEEDS INPUT — names + roles, confirmed in writing]
- **Relationship claims:** "Family-owned and operated" confirmed and safe as a tone signal.
  "Husband-and-wife," "couple," or any specific relationship claim PROHIBITED without written
  confirmation.
- **Supplier / franchise / dealer relationship:** [NEEDS INPUT — none stated]
- **Founded year:** 2023 (confirmed). Pre-founding experience: "Over 10 years of industry
  experience" (confirmed) — never phrase as "since [year]" or as a founding date.
- **Licenses / certifications:** TDLR **TACLA 132429E** (Texas A/C & refrigeration contractor).
  "Certified by the state of Texas" usable WITH the license number.
- **Insured:** confirmed. "Fully licensed and insured" — use freely.
- **Official tagline:** [NEEDS INPUT — none confirmed]
- **Review / reputation status:** [NEEDS INPUT] — no review widgets, ratings, counts, or
  `aggregateRating` schema until confirmed and actually displayed.

### Locations (two)

**HARLINGEN**
- GMB listing name = **NAP/schema name for this page**: "Texas HeatWave A/C and Heating"
  (mirror exactly; do not normalize to the brand canonical).
- Address: 3713 Fugaz Dr, Harlingen, TX 78550
- Phone (display): (956) 536-8353 — `tel:+19565368353`
- GMB "website" field → `https://www.texasheatwaveac.com/harlingen/`

**HOUSTON**
- GMB listing name = **NAP/schema name for this page**: "Texas Heatwave AC and Heating"
  (equals the brand canonical).
- Address: 18603 Oak Breeze Dr, Houston, TX 77084
- Phone (display): (832) 455-0157 — `tel:+18324550157`
- GMB "website" field → `https://www.texasheatwaveac.com/houston/`

**SHARED ACROSS BOTH**
- Email: texasheatwaveac@gmail.com
- Hours: Monday–Saturday 8:00 AM – 6:00 PM; Sunday closed (both locations)

> **Canonical display-phone rule (⚠ TWO-LOCATION VARIANT):** there is no single site-wide phone.
> Each number is canonical to its own location. On brand-level pages (root, service pages, About)
> show BOTH numbers with a clear location label, or route through the location switcher — never
> show one location's number as the brand default. Phone appears in three verified places PER
> LOCATION where that location is the subject: E.164 `tel:` href, JSON-LD `telephone`, meta/OG
> description.

## Canonical Host (LOCKED — non-negotiable)

- Canonical host: `https://www.texasheatwaveac.com` (www).
- Non-www (`texasheatwaveac.com`) → **301 permanent redirect** to www.
- EVERY absolute URL — canonical, `og:url`, twitter, JSON-LD `url`/`@id`/`BreadcrumbList`,
  `sitemap.xml`, `robots.txt` — uses `www.texasheatwaveac.com`, no exceptions. Internal links
  root-relative.
- Set `www.texasheatwaveac.com` as **Primary in Vercel on day one**, not at launch. Code and
  Vercel agree from the first deploy.
- Audit before launch: diff canonicals vs sitemap `<loc>` vs `og:url` → must return empty. Domain
  string matches the registered domain. No localhost/staging URL survives in any absolute field.

## Brand Palette (LOCKED — extracted from logo July 4, 2026)

Extracted from `brand_assets/texasheatwave-logo.png` via Python. The logo is a saturated
Texas-flag emblem; the site uses a **tasteful derived palette** (professional, usable on large
surfaces) rather than the literal loud flag colors — and per the harvest rule, red stays semantic,
never decorative. Define once in `:root` + Tailwind `theme.extend.colors`; reference everywhere.

**Site tokens (use these):**
- **Primary — deep navy `#1B3A6B`** — dominant UI: nav, footer, dark sections, headings on light.
- **Accent — gold `#FFA11D`** (the logo's "HEATWAVE" gold) — the single "pop": CTA fills, button
  backgrounds, hero accent, icons, on-dark highlights.
- **Accent-ink — `#B86A10`** (darkened gold) — **on-light fallback**: use for accent-colored TEXT,
  links, and dividers on white, where `#FFA11D` fails contrast. `#FFA11D` is fills/on-dark only.
- **Emergency red `#C41230`** — emergency/urgency ONLY (Emergency HVAC page, same-day/24-hr
  badges). Never decorative, never a primary.
- **Neutrals:** white body backgrounds; near-black `#1A1A1A` body text; neutral grays for muted
  text; white/silver for text on dark.
- **Optional interactive blue `#025ED6`** (the logo's flag blue) — permitted ONLY as a
  link/hover/focus interactive accent if desired; NOT a surface color. Skip if it competes with
  the gold accent.

**Rename the seeded Tailwind `glass` token** (`glass`, `--glass-primary/hover/light/pale/ultra`,
`text-glass-*`) to a brand-neutral name (e.g. `accent`) during the recolor — it's a leftover from
the auto-glass seed, not auto-glass copy, but the name is misleading.

**Logo's literal colors (reference only — do NOT use as UI surfaces):** flag blue `#025ED6`,
flag red `#F50300`, gold `#FFA11D` + highlight `#FFE44F`, chrome `#FEFEFE`.

## Site Architecture (LOCKED)

> **⚠ TWO-LOCATION DEVIATION throughout.** Directory-style trailing-slash URLs — LOCKED (see
> First Action). Each page is a `folder/index.html`. The template ships FLAT `.html` files, so a
> dedicated restructure step converts them into these folders BEFORE any content work. Mapping:
>
> | Template file (current, flat) | Becomes |
> |---|---|
> | `index.html` | `/` (stays root `index.html`) |
> | `about.html` | `/about/index.html` |
> | `thank-you.html` | `/thank-you/index.html` |
> | *(net-new — no template file)* | `/harlingen/index.html` |
> | *(net-new — no template file)* | `/houston/index.html` |
> | `services/service-one.html` … `service-six.html` | the 6 `/services/<slug>/index.html` |
> | `areas/city-one.html` … `city-six.html` | 6 of the 7 satellites `/<slug>/index.html` |
> | *(net-new — 7th satellite)* | `/the-woodlands/index.html` |
>
> The two location hubs are net-new (single-location template has no equivalent). After migrating
> content, DELETE the empty `services/` and `areas/` flat files — leave no
> `service-one.html`/`city-one.html` orphans (grep gate). Patch `serve.mjs` if needed so
> localhost resolves directory URLs the same as Vercel (preview must match production).

```
/                                   Root brand homepage — brand-level, NO single NAP
/harlingen/                         Location hub — full mini-homepage, own LocalBusiness/NAP/map/GMB
/houston/                           Location hub — full mini-homepage, own LocalBusiness/NAP/map/GMB

/services/ac-repair/                Service (shared / brand-wide, v1)
/services/ac-installation-replacement/
/services/heating-repair-installation/
/services/hvac-maintenance-tune-ups/
/services/emergency-hvac-service/
/services/indoor-air-quality/       (thermostats + smart thermostats fold in here)

  Harlingen-cluster satellites (flat root-level slugs):
/san-benito/   /weslaco/   /brownsville/

  Houston-cluster satellites (flat root-level slugs):
/katy/   /cypress/   /spring/   /the-woodlands/

/about/                             Brand-level About
/thank-you/                         noindex,nofollow — excluded from sitemap, disallowed in robots.txt
```

- 6 service pages, shared/brand-wide for v1 (both metros in body). Per-city forks DEFERRED to v2.
- 7 satellite city pages, split 3 (Harlingen) / 4 (Houston).
- Root homepage brand-level only — no PostalAddress, no single location's phone as "the" number.

### Navigation
- **Locations switcher** in nav showing **Harlingen** and **Houston** ONLY. Satellites never in nav.
- Services nav surfaces the six service pages.
- Each location hub has its own **"Areas We Serve"** section linking DOWN to that hub's satellites.
  Each satellite links back UP to its hub.
- Footer carries the full areas list for BOTH clusters on every page.
- **⚠ Mark the Locations switcher and each hub's "Areas We Serve" block as SHARED ZONES** — never
  modified during a satellite clone-and-localize pass.

## Services

**Six dedicated service pages (v1):** AC Repair · AC Installation & Replacement · Heating Repair &
Installation · HVAC Maintenance & Tune-Ups · Emergency HVAC Service · Indoor Air Quality.

**Full confirmed service list (surface in copy / offer catalog):** AC repair · AC installation &
replacement · heating repair & installation · preventive HVAC maintenance · seasonal tune-ups ·
emergency HVAC · indoor air quality · air purifier & UV light install (**Reme Halo confirmed
active**) · air filter & media cabinet install · thermostat & smart-thermostat upgrades (**folds
under the Indoor Air Quality page**, no dedicated page).

> **Template sections to DELETE / omit for this client**
> - **Attic insulation** — scraped but NOT client-confirmed. Do not include anywhere.
> - **Insurance & Financing carrier-logo module** (template home-services artifact) — no confirmed
>   financing program. Remove unless confirmed. Never invent carriers or terms.

## Locked Language (do not drift in any copy pass)

- **Guarantee:** "100% satisfaction guarantee." **30 days labor on small repairs.** Manufacturer
  warranty available on certain parts — **customer must ask if they qualify** (no blanket
  parts-warranty claim).
- **Tune-up promo:** "2 Performance Tune-Ups per Year — $99." CONFIRMED ACTIVE. Place ONLY inside a
  `<!-- PROMO-START -->` / `<!-- PROMO-END -->` comment zone so it rotates without touching
  permanent copy. The $99 figure is allowed only inside that zone.
- **Mission voice:** reliable, affordable, friendly, honest, respectful; fast turnaround;
  community-focused; residential and commercial.
- **Owner bio (About):** Miguel came up through the HVAC trade, learned hands-on, founded Texas
  Heatwave in 2023 to build a company reflecting his values. First-person voice OK on About.
- **Confirmed claims — use freely:** "Fully licensed and insured" · "Family-owned and operated" ·
  "Over 10 years of industry experience" · "Certified by the state of Texas" (with TDLR TACLA
  132429E).
- **Frozen / prohibited until written confirmation:** specific relationship claims; additional
  owner/staff names; any financing APR/rate/monthly figure; any review counts/ratings; experience
  framed as "since [year]."

## Always Do First

Invoke the **frontend-design** skill before writing any frontend code, if available in the current
environment. (Note: this skill may not be installed in Claude Code's environment — proceed without
it if unavailable; do not block on it.)

## Content Writing Methodology

For all page COPY/content, read and follow `SEO-CONTENT-PROMPT.md` (in the project root) as the
PRIMARY writing methodology before writing any page content. Apply the COMPLETE methodology — the
writing mission, all optimization guidelines (Google Algorithm + AI Systems), the balanced writing
approach, content structure, language guidelines, quality signals, and the Words to Avoid list. The
Local SEO Requirements below govern TECHNICAL implementation and work in tandem. If wording/content
approach ever conflicts, `SEO-CONTENT-PROMPT.md` takes precedence.
> Verify `SEO-CONTENT-PROMPT.md` is present in project knowledge / repo before a copy session — it
> was NOT in the on-disk project mirror at intake.

## Local SEO Requirements (technical)

This is a local service business — local SEO is the primary lead driver.

### Per-page metadata (every page)
- Unique `<title>` under 60 chars (see patterns below).
- Unique `<meta name="description">` under 160 chars: a service, a city, and a CTA with phone.
- `<meta name="keywords">` with local service+city terms.
- `<meta name="robots" content="index, follow, max-image-preview:large, max-snippet:-1, max-video-preview:-1">` (except thank-you).
- `<link rel="canonical">` to that page's own www URL.
- `<html lang="en">` and a proper viewport meta.

### Open Graph + Twitter (every page)
- `og:title`, `og:description`, `og:url` (www), `og:type`, `og:image`, `og:locale`, `og:site_name`.
- `twitter:card` (summary_large_image), `twitter:title`, `twitter:description`, `twitter:image`.
- `og:image` / `twitter:image` → 1200×630 (`brand_assets/og-image.jpg`) — flag: not yet created.

### Structured Data (JSON-LD)

> **⚠ TWO-LOCATION SCHEMA MODEL (replaces the template's single-homepage LocalBusiness):**
> - **Root `/` (brand level):** an **`Organization`** node
>   (`@id: https://www.texasheatwaveac.com/#organization`), `name` = brand canonical, `logo`,
>   `url`, `sameAs` (both GMB profiles when available), `areaServed` = FULL combined city list.
>   **No `PostalAddress`** (no single NAP). Root does NOT declare a LocalBusiness.
> - **`/harlingen/`:** `HVACBusiness`
>   (`@id: https://www.texasheatwaveac.com/harlingen/#localbusiness`), Harlingen `PostalAddress` +
>   `telephone` + `geo` + `openingHoursSpecification`, `parentOrganization` → `/#organization`,
>   `areaServed` = Harlingen + San Benito + Weslaco + Brownsville. `name` = Harlingen GMB string.
> - **`/houston/`:** `HVACBusiness`
>   (`@id: https://www.texasheatwaveac.com/houston/#localbusiness`), Houston `PostalAddress` +
>   `telephone` + `geo` + `openingHoursSpecification`, `parentOrganization` → `/#organization`,
>   `areaServed` = Houston + Katy + Cypress + Spring + The Woodlands. `name` = Houston GMB string.
> - **Satellite pages:** reference the parent HUB's `@id` (NOT a full re-declaration, NOT root).
>   `/katy/` → `/houston/#localbusiness`; `/san-benito/` → `/harlingen/#localbusiness`.
> - **`hasOfferCatalog` (six services):** carry on EACH location `HVACBusiness` node (both offer all
>   six); optionally reference from the root `Organization`. [CONFIRM at strategy lock.]
> - **`aggregateRating`:** OMIT everywhere until reviews confirmed displayed.
> - **License:** `additionalProperty` → TDLR TACLA 132429E on each location node.

Schema patterns locked across builds:
- **Service pages:** always 3 JSON-LD blocks — Service + FAQPage + BreadcrumbList. FAQPage
  non-optional (min **6** Q&As). Service references the parent business.
- **Satellite city pages:** always 3 blocks — LocalBusiness ref (same `@id` as the HUB, not a full
  re-declaration) + FAQPage + BreadcrumbList. FAQPage non-optional (min **4** city-scoped Q&As).
- **Location hub pages:** the `HVACBusiness` node above + BreadcrumbList; FAQPage recommended.
- **areaServed scoping:** root Organization carries the full list; each hub carries its own cluster;
  each satellite = that city only. Never copy the full list onto a satellite (dilutes relevance).
- aggregateRating: only when reviews are actually displayed.
- PostalAddress: both locations have public addresses → include on both hub nodes. Never on root.
- **Thank-you trio (atomic, verify together):** noindex/nofollow meta + excluded from sitemap.xml +
  Disallow in robots.txt. Any one without the other two = misconfigured.
- Per-page title collision: flagship service page title must differ from the homepage title even
  when they share the primary keyword (add "Near You," etc.).

### Visible on-page SEO
- Exactly ONE `<h1>` per page with the page's primary keyword.
- H2/H3 for hierarchy, no skipped levels.
- City names in human-readable body text, not just metadata.
- Service + city combinations appear naturally in copy.
- All images need descriptive alt text including service/location context where relevant.

### City pages — anti-duplicate rule (applies to the 7 satellites)
- Each satellite MUST have 30–40% unique content minimum.
- Do NOT just swap the city name — Google penalizes doorway pages.
- Reference local landmarks, neighborhoods, highways, or area-specific details per city.
- Unique intro paragraph + unique "why [City] chooses us" angle per page.
- Clone source: build the deepest/highest-volume satellite per cluster first as the CITY-PAGE
  TEMPLATE, then clone-and-localize via the CITY-SWAP zones.

### Technical SEO files
- `sitemap.xml`: root, both hubs, all 6 service pages, all 7 satellites, About. Exclude thank-you.
- `robots.txt`: allow crawl, disallow `/thank-you/`, point to
  `https://www.texasheatwaveac.com/sitemap.xml`.
- Thank-you page must have `<meta name="robots" content="noindex, nofollow">`.

### Title/description patterns (⚠ two-location variants)
- **Root homepage:** `AC Repair & HVAC in Harlingen & Houston, TX | Texas Heatwave AC and Heating`
- **Location hub:** `HVAC & AC Repair in [Harlingen|Houston], TX | Texas Heatwave AC and Heating`
- **Service page (shared):** `[Service] in Harlingen & Houston, TX | Texas Heatwave AC and Heating`
- **Satellite city page:** `[Primary Service] in [City], TX | Texas Heatwave AC and Heating`

## Final CTA Section Pattern (every page)

All pages end with the same final CTA section just before the footer:
- Background: `brand_assets/cta-background.jpg` with a dark overlay (~55–65% opacity) for
  readability.
- Headline + supporting copy + dual CTAs (Call + Get a Free Quote).
- Same treatment across all pages for brand consistency.
- **⚠ On brand-level pages the "Call" CTA must resolve the two-location phone ambiguity** (dual
  call buttons labeled by city, or route through the location switcher) — never hardcode one
  location's number as the brand default.

## Brand Assets

Always check the `brand_assets/` folder before designing. If real assets exist there, use them —
do not use placeholders where real assets are available. If a logo is present, use it. If a palette
is defined, use those exact values. Document EXACT filenames from `ls brand_assets/` — do not assume
`_2x_` vs `@2x` conventions.

> **⚠ STALE AUTO-GLASS SEED — cleanup (recon July 4, 2026):** the repo was seeded from the
> OptiGlass auto-glass build. `brand_assets/work/` held McAllen windshield/headlight photos and
> the hero/CTA backgrounds were auto-glass. **Juan is removing the hero/CTA images and the
> `work/` folder.** Do NOT reference any of those old files. Also grep the `.html` page bodies
> for `windshield|glass|OptiGlass|McAllen|auto` before building on a template page — the tokens
> are generic but the seeded page copy may not be.

- Logo: **LANDED in `brand_assets/`** (July 4, 2026). Files: `texasheatwave-logo.png` (master,
  trimmed transparent, 806×781), `texasheatwave-logo-nav.png` (186×180, nav @~90px), and
  `texasheatwave-logo-footer.png` (248×240, footer @~120px). Transparent — no plate needed on
  navy. Size the nav bar off the logo height (~88–96px); busy near-square emblem, so verify the
  "AC & HEATING" banner stays legible in the screenshot pass. (Original upload was
  `texasheatwavelogo.png`, NOT the `IMG_0405.png` named in intake — intake reference was wrong.)
- Hero background: **removed** (was auto-glass). PENDING [NEEDS INPUT] — use a placehold.co
  placeholder at final hero dimensions, flag for swap.
- Final-CTA background: **removed** (was auto-glass). PENDING [NEEDS INPUT] — placeholder, flag.
- og-image: `brand_assets/og-image.jpg` (1200×630) — not yet created, flag before launch.

### Integration placeholders (wire per client — all PENDING)
- `<!-- GHL CONTACT FORM EMBED GOES HERE -->`
- `<!-- GHL CHAT WIDGET SCRIPT GOES HERE -->` (before `</body>`)
- `<!-- GHL EXTERNAL TRACKING SCRIPT GOES HERE -->` (in `<head>`)
- `<!-- GHL REVIEW WIDGET EMBED GOES HERE -->` (only after reputation confirmed)
- `<!-- GOOGLE MAPS EMBED GOES HERE -->` — **two maps: Harlingen map on `/harlingen/`, Houston map
  on `/houston/`.**

## Photo Tier Allocation (default — override per client)

Lock at strategy session. Do not re-derive per build session. No inventory/gallery page on this
build. **Flagship service = AC Repair (LOCKED July 4, 2026)** — highest lead volume / most calls;
gets 5 body photos and becomes the SERVICE-PAGE clone template. AC Installation & Replacement is
the secondary push service (higher ticket). All other service pages are standard tier.

| Page type | Body photos | Hero |
|-----------|-------------|------|
| Flagship service (primary moneymaker) | 5 | ✓ |
| Secondary push service | 3 | ✓ |
| Standard service | 2 | ✓ |
| Location hub (`/harlingen/`, `/houston/`) — mini-homepage | 3 | ✓ |
| Satellite city page | 1 | ✓ |
| About | 2 | ✓ |

Rules:
- One-photo-one-slot across all pages — no photo appears twice on the same page.
- Cross-page reuse minimized. If a real photo is location-specific, do not reuse it across the
  other metro's pages (a Harlingen job photo should not appear on a Houston page).
- Excluded photo types: readable license plates, strong tilt/rotation, stained/damaged interiors.
- Owner/people photo slots: `aspect-[3/4]` container + `object-position: center top`. Portrait is
  the norm for headshots; landscape crops faces too tightly.
- Logo filenames: document EXACT filenames confirmed by `ls brand_assets/`.
- All photos PENDING [NEEDS INPUT] — build with placehold.co at exact final dimensions, write FINAL
  alt text now, swap real photos in a later find-and-replace pass. Flag pending; do not treat a page
  as incomplete for missing photos.

## Hero & Asset Patterns

### Hero background (default — all pages)
Full-bleed static image: full-viewport min-h-screen, left-anchored hero-outer/hero-text-block
container, background image + dark overlay + edge vignette + text-shadows. Default for every page,
including the root homepage and both location hubs.

### Hero video (enhancement — only when client provides a usable clip)
Root homepage hero only. Replaces the static image on the homepage; static image becomes the
poster/fallback. Mandatory sequence — never skip steps:
1. Trim only first → save as preview file → client approves in/out points
2. Compress separately (H.264, strip audio, ~2-3MB target)
3. Wire into the hero last, replacing the static image source
gitignore: raw source file + trim preview. Only the final compressed clip gets committed.

### Satellite city-page clone pattern
Four CITY-SWAP comment zones mark unique content per city:
```
<!-- CITY-SWAP: intro -->
<!-- CITY-SWAP: local-anchors -->
<!-- CITY-SWAP: why-city -->
<!-- CITY-SWAP: faq -->
```
Everything else is a SHARED zone. The Locations switcher and each hub's "Areas We Serve" section
must be explicitly marked and NEVER touched during a satellite clone pass:
```
<!-- SHARED ZONE: Locations switcher / Areas We Serve —
     do NOT modify during satellite clone-and-localize pass -->
```

### Screenshot discipline
Claude Code MUST save actual PNG files to `./temporary screenshots/` and report the exact file
path. Prose descriptions of a page are not a substitute for a real screenshot. Non-negotiable.

## Reference Images

For THIS build we create ORIGINAL pages from the brief, NOT matching a provided reference. The
reference-matching rules apply ONLY when a reference image is explicitly provided.

If a reference image is provided: match layout, spacing, typography, and color exactly. Swap in
placeholder content (images via https://placehold.co/, generic copy). Do not improve or add to the
design. Screenshot your output, compare against the reference, fix mismatches, re-screenshot — at
least 2 comparison rounds. Stop only when no visible differences remain or the user says so.

If no reference image: design from scratch with high craft (see guardrails below).

## Local Server

- Always serve on localhost — never screenshot a `file:///` URL.
- Start the dev server: `node serve.mjs` (serves the project root at http://localhost:3000).
- `serve.mjs` lives in the project root. Start it in the background before taking screenshots.
- If the server is already running, do not start a second instance.

## Screenshot Workflow

- Always screenshot from localhost: `node screenshot.mjs http://localhost:3000`
- Screenshots save to `./temporary screenshots/screenshot-N.png` (auto-incremented, never overwritten).
- Optional label suffix: `node screenshot.mjs http://localhost:3000 label` → `screenshot-N-label.png`
- `screenshot.mjs` lives in the project root. Use it as-is.
- After screenshotting, read the PNG from `temporary screenshots/` with the Read tool and analyze it.
- When comparing, be specific: "heading is 32px but reference shows ~24px", "card gap is 16px but should be 24px".
- Check: spacing/padding, font size/weight/line-height, colors (exact hex), alignment, border-radius, shadows, image sizing.
- Minimum 2 screenshot/correction rounds before reporting a page done.

## Output Defaults

- Self-contained HTML files, styles inline in `<style>`/Tailwind config, unless the user says otherwise.
- Tailwind CSS via CDN: `<script src="https://cdn.tailwindcss.com"></script>`.
- Placeholder images: https://placehold.co/WIDTHxHEIGHT (at exact final dimensions).
- Mobile-first responsive.

## Anti-Generic Guardrails

- **Colors**: Never use default Tailwind palette (indigo-500, blue-600, etc.). Drive everything from
  the brand tokens and derive shades from them. Never ship red as a decorative/default primary.
- **Section rhythm**: deliberate alternating light/dark; pure-white content backgrounds; exactly one
  dark section per file (footer) plus the dark hero. Navy bands + gray fills are the generic tell.
- **Shadows**: Never use flat `shadow-md`. Use layered, color-tinted shadows with low opacity.
- **Typography**: Never use the same font for headings and body. Pair a display/serif with a clean
  sans. Tight tracking (-0.03em) on large headings, generous line-height (1.7) on body.
- **Gradients**: Layer multiple radial gradients. Add grain/texture via SVG noise filter for depth.
  Never describe "a gradient for text placement" to an image generator (it paints a literal black
  panel) — describe natural directional lighting shadow instead.
- **Animations**: Only animate `transform` and `opacity`. Never `transition-all`. Spring-style easing.
- **Interactive states**: Every clickable element needs hover, focus-visible, and active states. No exceptions.
- **Images**: aspect-ratio containers (default 4/3), never fixed `h-[Npx]` (crops/zooms). Add a
  gradient overlay (`bg-gradient-to-t from-black/60`) and a `mix-blend-multiply` color treatment.
  Overlay opacity ~0.7 for legible text over photos.
- **Spacing**: Intentional, consistent spacing tokens — not random Tailwind steps.
- **Depth**: Surfaces use a layering system (base → elevated → floating), not all on one z-plane.

## Hard Rules

- Do not add sections, features, or content not in the reference (when a reference is provided).
- Do not "improve" a reference design — match it (when a reference is provided).
- Do not stop after one screenshot pass.
- Do not use `transition-all`.
- Do not use default Tailwind blue/indigo as the primary color.
- Do not publish fixed prices for quote-driven work — route pricing intent to quote/visit/call.
  Applies in body copy, FAQ answers, AND JSON-LD Offer blocks. EXCEPTION: the $99 tune-up promo
  inside its PROMO-START/END zone.
- Do not state or imply any APR, interest rate, specific monthly payment, or credit score threshold
  for financing unless explicitly confirmed in this file. Keep financing language general — and only
  if financing is confirmed to exist at all.
- Do not use "husband-and-wife team," "couple," or any relationship claim without explicit written
  confirmation. "Family-owned and operated" is a safe tone signal.
- Product upgrades that carry exclusions must be documented as a PAIRED entry in CLAUDE.md: the
  upgrade description AND its exclusion list together. They cannot be decoupled during a build prompt.
- Do not add review widgets, star ratings, or review counts (or `aggregateRating`) until reputation
  status is confirmed with the client.
- Do not infer ownership, roles, or relationships from social media posts. Confirm directly.
- Do not include attic insulation.
- Do not hardcode one location's phone as the brand-wide number on brand-level pages.

## Git & Deploy Discipline

- Commit or push only when the user asks. If on the default branch, branch first.
- **Repoint `origin` to the dedicated client repo BEFORE any commits** (not `nexor-template`).
  Verify the Vercel project's Git integration target before the first deploy — a hidden integration
  pointing at nexor-template has caused a live outage before.
- Keep tokens consistent across files when editing — a renamed service or city must update its
  filename, all hrefs, nav/footer labels, schema, title/meta, and breadcrumb together.
- Three-command pre-commit check every commit without exception: `git status` (scope),
  `git branch` (correct branch, not template main), `git remote -v` (correct client repo — not
  nexor-template). Never skip.
- Logical commit separation: CLAUDE.md → own commit; brand_assets/ → own commit; page builds →
  grouped by phase. Never mix client-layer decisions with build work in one commit.
- Commit assets immediately on placement. Do not batch asset commits with page edits.
- Vercel = dashboard-only (plain HTML auto-detects "Other," no build command, root `./`). gitignore
  raw video intermediates. Set `www.texasheatwaveac.com` as Primary in Vercel on day one.
- Submit sitemap to GSC as the full URL: `https://www.texasheatwaveac.com/sitemap.xml` — not the
  bare filename.
- GSC indexing priority order: service pages → `/harlingen/` → `/houston/` → satellite cities →
  about. Daily cap ~10–12 URL inspections. Spread across days.
- Re-check homepage + both location canonical fields in GSC after 3–5 days post-launch — first real
  confirmation that the host migration held.

## Zero-Remaining Grep — hard deploy gate

Before "done," grep returns ZERO for: placeholder tokens (`Your Business Name`, `Service One`–`Six`,
`[City]`, `[Region]`, `(555) 000-0000`, `hello@yourbusiness.com`, `yourbusiness.com`,
`city-one`…`city-six`, `service-one`…`service-six`); any localhost/staging URL in an absolute field;
old/placeholder color tokens; `[NEEDS INPUT]` in shipped copy. Additional checks: `hasOfferCatalog`
service count == 6 (live service-page count); E.164 numbers well-formed (`+19565368353`,
`+18324550157`); each location NAP string matches its OWN GMB exactly.
