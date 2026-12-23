# Retired: the old package builder at /calculator/

Retired 2026-12-23 (full audit, item 42, Sean's go). This folder is never served (`_redirects` sends `/docs/*` to `/`).

## What the old way did
- `calculator/index.html` was a full package builder behind a code (`?session=` or the saved `fi_session_token`). Without a code it sent people to `/?src=calculator#inquiry`.
- It read prices from `/api/pricing/constants`, kept its own copy of them as a fallback, and drew the rows from `fi-breakdown.js`.
- Save posted `/api/package/dream` and then `/api/package/save`.
- Linked from the homepage footer, the 404 page, the film player, and as the fallback pricing button on /thanks and /start.

## Why it was replaced
- Save failed every time since 3/16/2026 (the server's table still pointed at a retired one). Fixing it would have switched old texts and emails back on.
- Every couple has their own pricing page since 2026-09-15 (prep.flyiniris.com/yours/...), with a builder that works.

## The one way now
- `/calculator/` is a small page that only forwards: to the couple's own page when this browser knows it or the server gives it for the code in the link (`yoursUrl` on `GET /api/session/:code`), else to `/#quiz`. It accepts only `https://prep.flyiniris.com/yours/` addresses.
- /thanks and /start show the pricing button only when the couple's own page is known. Otherwise the link is in their email.
- The page has no Google or Meta tag: it hands over at once and the next page counts the visit. Its line in the pre-push tag list went with it.

Last commit that still had the old page: 975f976. See it with `git show 975f976:calculator/index.html`.
