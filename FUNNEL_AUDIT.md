# Shiraj Life (`shirajlife.com`) — Conversion Funnel Audit & Spec

**Date:** 2026-12-10  
**Scope:** `index.html`, `services.html`, `work.html`, `contact.html`, `_worker.js`, `cf-tools.ps1`, `site-interactive.js`

---

## 1. Conversion Leaks Identified

| # | Page / File | Leak / Issue | Impact | Fix Applied |
|---|---|---|---|---|
| 1 | `index.html` | Hero primary CTA routed to `portal.html` (internal app hub) instead of lead capture / discovery audit | High-intent visitors bounced into demo portal without submitting contact info | Primary CTA → `contact.html?offer=free-audit` ("Book Free 15-Min Audit"), secondary → `work.html`, plus direct WhatsApp quick-chat |
| 2 | `contact.html` | Form only asked `name`, `email`, `service`, `message` — no `project_type`, `budget`, `timeline`, or `company` | Unqualified leads, slow scoping back-and-forth | Added structured qualification fields + URL query pre-fill (`?project=...&subject=...&offer=...`) |
| 3 | `contact.html` | No UTM/referrer attribution or post-submit instant WhatsApp handoff | Lost attribution & slow response loop after form submit | Added hidden UTM/referrer capture, `shirajTrack('lead_submit')`, and instant WhatsApp handoff CTA |
| 4 | `contact.html`, `services.html`, `work.html` | Missing direct WhatsApp / instant booking CTA & Free Audit lead magnet | Mobile/high-urgency buyers had no 1-tap chat path | Added `https://wa.me/917715962857` pre-filled WhatsApp CTAs + Free 15-Min Architecture & ROI Audit offer |
| 5 | `index.html`, `services.html`, `work.html`, `contact.html` | `index.html` `og:image` pointed to missing `https://shiraj.life/og-image.png`; `services.html`, `work.html`, `contact.html` lacked OG/Twitter/canonical tags | Broken social link previews & weak SEO indexing | Added full OG, Twitter Card, and canonical tags (`https://shirajlife.com/...`) using existing `hero-network-bg.png` |
| 6 | `work.html` | Vault cards lacked visual preview strips and direct "Build something like this" inquiry CTAs; AI automation pipelines missing | Visitors browsed portfolio without a frictionless path to inquire on a specific build | Added visual preview headers, AI Automation category (`ai`), and per-card "Build something like this →" CTAs |
| 7 | `cf-tools.ps1` | `Copy-Item -Recurse $iconsDir -Destination (Join-Path $dist "icons")` nested `dist\icons\icons` on repeat builds | Broken PWA/icon paths in `dist/` on subsequent deploys | Clean `dist\icons` before copying |

---

## 2. Conversion Funnel Architecture

```
[Organic / Social / Direct]
        │
        ▼
  index.html / services.html / work.html
   ├─ Primary CTA: "Book Free 15-Min Audit" ──► contact.html?offer=free-audit
   ├─ Card CTA: "Build something like this" ──► contact.html?project=<Name>&subject=Build+Similar
   └─ Instant CTA: "WhatsApp Direct" ─────────► https://wa.me/917715962857?text=...
        │
        ▼
  contact.html (Qualified Lead Capture)
   ├─ Fields: Name, Email, Company, Project Type, Budget, Timeline, Brief
   ├─ Hidden Attribution: utm_source, utm_medium, utm_campaign, referrer, landing_page
   └─ Post-Submit: FormSubmit AJAX + Instant WhatsApp Handoff with pre-filled brief
```

---

## 3. Lead Form & CTA Tracking Spec (`site-interactive.js`)

- **Helper:** `window.shirajTrack(eventName, payload)`
  - Pushes `{ event: eventName, ...payload, ts, path }` to `window.dataLayer` (GA4/GTM compatible).
  - Persists last 50 funnel events in `localStorage['shiraj_funnel_events']` for local diagnostics.
- **Tracked Events:**
  - `cta_click`: Any element with `data-track="<label>"` (hero audit CTA, WhatsApp CTA, "Build something like this" card CTA).
  - `lead_submit`: Fired on `contact.html` form submission with `project_type`, `budget`, `timeline`, `offer`, and UTM attribution.
  - `whatsapp_handoff`: Fired when user clicks WhatsApp direct or post-submit WhatsApp handoff.
- **UTM Persistence:** On page load, `utm_source`, `utm_medium`, `utm_campaign`, and `document.referrer` are captured into `sessionStorage['shiraj_utm']` and injected into hidden form inputs on `contact.html`.

---

## 4. Cloudflare Pages Deploy Pipeline Check

- **Project:** `shirajlife` (`shirajlife.pages.dev`, custom domain `shirajlife.com` + `ritudesigner.shirajlife.com`)
- **Build Output:** `dist/` (`wrangler.toml` → `pages_build_output_dir = "dist"`)
- **Edge Routing (`_worker.js`):**
  - `ritudesigner.shirajlife.com` → rewrites `/` to `/ritu-designer.html`
  - All other routes → `env.ASSETS.fetch(request)`
- **Verification Commands:**
  - `.\cf-tools.ps1 verify` → Token active
  - `.\cf-tools.ps1 pages` → Lists `shirajlife` Pages project & domains
  - `.\cf-tools.ps1 deploy` → Rebuilds `dist/` cleanly and deploys via `wrangler pages deploy`
