# Retired: the hand-made package page with a Lock In button

Retired 2026-12-23 (full audit, item 38, board #1190, Sean's go). This folder is never served (`_redirects` sends `/docs/*` to `/`).

## What the old way did
- One static page under `yours/`, made by hand for one couple before their discovery call: films, both tiers, a package builder and a "Lock In This Package Instead" button.
- The page carried its own code in plain sight and posted to `/api/yours/<slug>/viewed` (on open) and `/api/yours/<slug>/submit` (on the button).

## Why it was taken down
- Anyone who read the page source could send a false lock in: an alert to Sean, changed package fields in GHL and a draft contract.
- Every couple who inquires has their own private page since 2026-09-15, made by the Worker (prep.flyiniris.com/yours/...), with its own builder and send button.

## The one way now
- The old address goes to the homepage. The code stays in this public repo's history, so the Worker's matching entry (`YOURS_SLUG_TO_CONTACT` in iris-automation `src/index.ts`) has to go too. That is what makes the code worthless.
- The other page in `yours/` has been read only since its agreement was signed: no button, no code, no calls to our server.

Last commit that still had the page: 975f976.
