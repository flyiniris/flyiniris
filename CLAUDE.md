<!-- token-budget: 3000 (estimate = file bytes / 4; enforced by .githooks/pre-push claude-md-checks) -->
# CLAUDE.md: Flyin' Iris website, film delivery, video infrastructure

**VENTURE: Flyin' Iris.** Cloudflare account `...f369 (full value in wrangler.toml)`. This machine's wrangler login also sees the MKE Web Labs account `7c0cb7ab`, and MKE work has landed in the Flyin' Iris account before, so every wrangler.toml here pins `account_id`. Never run a command in this repo against the MKE account, and never let MKE Web Labs work, docs, branding or credentials into it.

Source of truth precedence: live code, then generated docs (iris-automation docs/knowledge/atlas/generated/), then docs/knowledge/, then everything older; when two disagree, the higher one wins.

Machine-wide invariants (copy rules, commit hygiene, secrets, pre-build validation) live in the global `~/.claude/CLAUDE.md` and are not restated here.

## What this repo is

The static Cloudflare Pages site: flyiniris.com (inquiry-first funnel), the agreement SPA shells, per-couple film delivery pages under `films/`, and the delivery tooling under `delivery/`. Deploys to production on git push to main.

State as of 2026-10-01: the inquiry-first funnel (below) is live; `start.html` serves /start, the guided inquiry flow (live 2026-07-12; ads go to the homepage, not here); `films.html` is the public portfolio page; delivery pages: amanda-boris, rachel-michael-street and matt-haley (older, baked-in videos; matt-haley's API fetch to prep.flyiniris.com is blocked by the site CSP), plus 26 API-driven 2026 couple shells (batch 2026-10-01, list in delivery/live/batch-2026-10.json) and the business-mode client page window-world (with a static event page, films/window-world/honor-flight-golf/, linked from it via the eventLinks config in delivery/live/window-world.json), all loading videos from api.flyiniris.com/api/delivery/:slug/videos (films appear after Sean or Sierra approves them in the drop-folder pipeline); `venues/` pages exist; on-site film thumbnails link to `/yours?film={slug}`, and `/watch` is a 200 rewrite to the same film player (`yours.html`, renamed 2026-09-15; `/yours` keeps working). The film player strips personal query params (fn, vn, wd, fc, fv) before GA4 and the pixel load (2026-09-26). The old video-match worker is archived at `delivery/archive/video-match/` (shadowed from serving); live matching runs in the iris-automation Worker.

## Cross-repo source of truth (locked 2026-05-08)

This repo is NOT the source of truth for pricing, brand, voice, or cross-cutting standards. Those live in `C:\Users\flyin\Claude Projects\iris-automation\`:

| Topic | Canonical | Rule |
|---|---|---|
| Pricing constants | `src/pricing.ts` | Calculators here MIRROR those constants exactly (gated pages only). When pricing.ts changes, this repo follows, never the reverse. Client-side constants come from `/api/pricing/constants`, never hardcoded fresh. |
| Brand (colors, fonts, voice, copy rules) | `docs/knowledge/brand.md` | Any UI or copy work here references that doc. |
| FOMO live availability | `src/lib/fomo-spots.ts` via `/api/pricing/constants` | Never hardcode spot counts. |
| GHL field map, pipeline, IDs | `docs/knowledge/atlas/generated/ghl.md` | Canonical. |

If a question about pricing, copy, brand, or a cross-cutting standard arises while working here, the answer lives in iris-automation. Read those files first; if still ambiguous, ask Sean.

## CRITICAL RULES

1. Pushing to main deploys PRODUCTION. Feature work happens on branches; Sean reviews the branch preview and merges.
2. This is a Windows machine; when scripts are the deliverable, provide both .sh (bash/WSL) and .ps1 (PowerShell) versions.
3. Film delivery pages live at flyiniris.com/films/{slug} via Pages routing; their source tooling is `delivery/`.
4. Every committed file is served publicly by Pages; this repo is PUBLIC on GitHub. There is no ignore mechanism (.cfignore is a myth). Internal docs and tooling either stay out of the repo or get a shadowing 301 in `_redirects` (see the block at the top of that file). Never commit secrets, GHL IDs, or ops notes.
5. `_headers` carries the CSP. Any page that adds a new third-party origin MUST add it to the CSP in the same commit or the resource is silently blocked.
6. TRACKING IS SACRED (Sean, 2026-07-08, after the CSP analytics blackout). No change may remove or break GTM (GTM-M74R95NX), GA4 (G-XGSWD6JW3E), the Meta pixel, or the CSP origins they depend on. Any edit to `_headers` or a page head re-verifies analytics live post-deploy (console clean of CSP refusals, GA4 collect returns 2xx). The pre-push hook enforces a tag manifest on every push; if a page legitimately changes its tags, update the manifest in `.githooks/pre-push` in the same commit. Incident: iris-automation docs/knowledge/incidents/2026-07-08-csp-analytics-blackout.md.
7. `brand-kit/` is documentation of production and must never drift from it. Any commit that modifies anything under `brand-kit/` MUST end its session summary with the line: "BRAND KIT CHANGED: re-upload brand-kit.md, brand-tokens.css, and updated screenshots to the Fly Iris Film Redesign project in Claude Design." And whenever shipped page styling changes in a way that alters values the kit documents (colors, fonts, buttons, spacing, signature treatments), the same session must update `brand-kit/` to match and emit that same line.

## FUNNEL ARCHITECTURE (locked 2026-07-03, session site/selling-machine)

The site is an inquiry-first funnel. Exact pricing is NEVER shown to anonymous visitors (copy, schema, and page-source JS all stay price-free). TWO standing exceptions: /start's Team-available screen shows "starting at $2,800" (Sean-approved 2026-07-10), and the homepage inquiry form shows "Collections start at $2,800." under its subtext (since 6495dd3, 2026-08-24). Both are static copy mirroring TEAM_BASE in pricing.ts; when pricing.ts changes, both follow.
- start.html is /start, the guided inquiry flow (live 2026-07-12, rework 2026-07-13; not vetted by Sean, no ad traffic): one question per screen, live availability routing via /api/availability (open / Team pitch / both-booked waitlist with submissionType 'waitlist'), film lightbox on the teaser HLS masters. The real /webhook/inquiry POST fires at vibe completion, phoneless (phone '' and smsNonMarketing 'No'); the phone screen is a post-submit OPTIONAL step with no step number, no back button, and a skip ghost, and it calls POST /api/inquiry/enrich-phone fire-and-forget (all response cases advance to confirm; the receipt line mentions a text only when the response said smsSent true). A no-date ghost on the date screen skips the availability check and submits weddingDate blank (Worker dateless handling); that path gets its own confirm H1 and "Details in" strip step. Progress is n/3 with vibe the final step. The welcome screen plays hero-9x16-v3.mp4 as a poster-first strip (WELCOME_VIDEO in page source is the one-line swap point for a future ad master). Tracking mirrors index (pixel + CAPI dedup event_id, GA4, Clarity); the pre-push tag manifest covers start.html and 404.html. ?offer=doc gates the welcome documentary-offer chip and a quiet echo line on the capture screen (session-only read, never persisted); the confirm screen's offer closer renders only while /api/pricing/constants (fetched post-submit) reports fomoFreeSpot true, with the live spot count (FOMO scarcity copy is deliberate marketing: never change it, Sean 2026-09-25). No pre-call copy may promise a date hold (booking a call holds nothing; only a post-call S&S soft hold exists).
- index.html renders the short inquiry form at #quiz (#inquiry alias): first names, email, optional phone, wedding date (inline availability check; a "We don't have a date yet" tick submits weddingDate blank with /start's no-date note), venue optional, a REQUIRED "How did you find us?" select (#qf-found; the four referral answers reveal an optional Referral Name), one non-marketing SMS checkbox shown only with a valid number, and a Turnstile widget (submits go through the Turnstile post helper).
- Submit POSTs /webhook/inquiry on the Worker with event_id + attribution; the response's session_token goes to localStorage (fi_session_token) and the couple routes to /thanks?session=TOKEN.
- thanks.html is the router (order since 2026-11-16: confirm, pricing link, Google proof block, calendar, film match below it): availability payoff + film match, PRIMARY embedded booking widget (book.flyiniris.com/widget/booking/Kd7zWqsXzAswGHR1HuDR), SECONDARY the couple's /yours page when the inquiry response carried yours_url (localStorage fi_yours_url, pinned to the token by fi_yours_url_for), else no pricing button (the link is in their email; /start's confirm does the same). Homepage submits of a both-booked date go as submissionType 'waitlist' like /start, and /thanks swaps its copy via fi_waitlist_for.
- /calculator/ was retired 2026-12-23 and only forwards old links: the couple's own page (prep.flyiniris.com/yours/, from fi_yours_url or yoursUrl on /api/session/:token), else /#quiz (docs/retired/old-calculator-page.md). experience.html still saves with POST /api/package/dream THEN /api/package/save (save alone stores no config; that ordering is load-bearing). saved.html renders the saved package and ends in book-a-call.
- Pricing constants mirror src/pricing.ts on the GATED pages only.
Worker-side follow-ups for this funnel are specced at iris-automation/docs/plans/backend-brief-site-funnel-2026-07-03.md (moved out of this repo 2026-07-04 because Pages serves every committed file).

## Delivery platform (pointers, not detail)

Operational truth lives inside `delivery/`: `delivery/README.md` (setup), `delivery/RUNBOOK.md` (the per-couple workflow, START HERE), `delivery/workflow-guide.md`. This file intentionally holds no schema, bucket-layout, or player detail; the last inline copy of those rotted.

- Streams (one way only): made by FI-Pipeline, never by scripts in this repo (old ones retired 2026-12-04, see `docs/retired/old-hls-ladder.md`). Since 2026-12-04 the drop-folder pipeline (`C:\Users\flyin\FI-Pipeline\app\pipeline.py`: streams, R2 upload of streams + original + thumbnail, report to Studio) writes the v2 ladder for every new film; the ladder lives once in `FI-Pipeline\app\hls_ladder.py`. Old films are moved with `FI-Pipeline\scripts\reencode_heavy_night.py`, or `scripts\reencode_hls_v2.py <slug> <work_dir> <video_id>=<FINAL.mp4>` (uploads to `couples/<slug>/hls/<video_id>/v2/` and checks it) + `scripts\promote_v2_in_place.py`. The ladder is the TV-proven v2: 480p, 720p, 1080p, 4K H.264 plus 4K HEVC fMP4, capped VBR, fixed 6 s pieces, measured BANDWIDTH and CODECS; a 4K peak over 31 Mbps or a piece over 7 s fails the film. Bucket `fi-films`, rclone remote `r2fi`.
- Page generation: `delivery/generate-film-page.js` + `generate-batch.js` from the template `delivery/templates/couple-page.html`. Live sample config: `delivery/sample/avery-jordan.json` (field names there are canonical; older docs showing `names`/`date` arrays are dead).
- Player: Vidstack, version-pinned in the template (currently @1.15.4; the CDN build of 1.15.5 has a bare "fscreen" import and never defines the player, so never pin it). Container-only CSS; never `!important` or `aspect-ratio` on the player element (see delivery/RUNBOOK.md).
- Streaming worker: `delivery/workers/video-serve/` serves video.flyiniris.com (HLS, thumbs, password auth, signed downloads).
- Studio attaches delivery video on delivery day via a load-time D1 read (`delivery_video_config`); pages are batch pre-generated ahead of time and never redeployed for video attach.

## Deployment

Push to main = production deploy via Cloudflare Pages. Branch pushes get preview URLs for review. After deploying customer-facing changes, do a multi-page browser smoke (funnel pages especially).
