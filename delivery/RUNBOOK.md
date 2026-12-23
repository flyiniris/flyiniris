# Couple Page Runbook

The single recipe for "Sierra & Sean delivered a wedding, now ship the
couple's page." Use this when a wedding's MP4s are final.

For schema details, worker internals, troubleshooting, and the long
form of every step below, see [workflow-guide.md](workflow-guide.md).

## When to run this

When Sierra hands Sean the final-cut MP4s for a couple. The end result
is a private page at `https://flyiniris.com/films/<slug>/` that the
couple can stream and download from with their password.

## TL;DR happy path (Sean's RTX laptop, ~20 min for an 8-clip catalog)

**1. Put MP4s in a clean folder.** Filenames become the video ids.
Lowercase, hyphens for spaces, no special characters.

```
C:\Videos\<slug>\
  teaser.mp4
  highlight.mp4
  ceremony.mp4
  speeches.mp4
  ...
```

**2. Create the couple config.** Copy the sample and edit.

```powershell
Copy-Item "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\sample\amanda-boris.json" "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\live\<slug>.json"
```

In the new file: set `slug`, `coupleNames` ("Name1 & Name2"),
`weddingDate`, `password` (random, never initials plus date; Studio can
generate it, see workflow-guide.md Step 5). Add one `videos[]` entry per MP4 file.
Mark up to 5 with `"hero": true` (typically teaser, highlight, plus
story-session if delivered).

**3. Streams and upload come from FI-Pipeline.** Streams are made by FI-Pipeline, never by scripts in this repo (old ones retired 2026-12-04, see `docs/retired/old-hls-ladder.md`). Since 2026-12-04 the drop-folder pipeline (`C:\Users\flyin\FI-Pipeline\app\pipeline.py`: streams, R2 upload of streams + original + thumbnail, report to Studio) writes the v2 ladder for every new film; the ladder lives once in `FI-Pipeline\app\hls_ladder.py`. Old films are moved with `FI-Pipeline\scripts\reencode_heavy_night.py`, or `scripts\reencode_hls_v2.py <slug> <work_dir> <video_id>=<FINAL.mp4>` (uploads to `couples/<slug>/hls/<video_id>/v2/` and checks it) + `scripts\promote_v2_in_place.py`. The ladder is the TV-proven v2: 480p, 720p, 1080p, 4K H.264 plus 4K HEVC fMP4, capped VBR, fixed 6 s pieces, measured BANDWIDTH and CODECS; a 4K peak over 31 Mbps or a piece over 7 s fails the film.

**4. Set password, generate, ship.**

```powershell
cd "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\workers\video-serve"
wrangler kv key put --remote --binding=PASSWORDS "<slug>" "<password-from-config>"
cd ..\..\..
node delivery/generate-film-page.js delivery/live/<slug>.json
git add films/<slug>/ ; git commit -m "Add <Couple Names> film delivery page" ; git push
```

Page is live at `https://flyiniris.com/films/<slug>/` within 60 to 90
seconds of the push.

## Verify before sending the URL to the couple

- [ ] Hit `flyiniris.com/films/<slug>/`, hard reload (Ctrl+Shift+R).
- [ ] Hero videos play, thumbnails render at 16:9 before click.
- [ ] Watch the Full Day plays through, fullscreen persists across clips.
- [ ] Download password works. Try one download.
- [ ] Open on phone. Layout looks right.

If anything looks wrong, see [workflow-guide.md](workflow-guide.md)
section "Troubleshooting."

## Prerequisites (one-time per machine)

Sean's laptop already has all of these. If you set this up on a fresh
machine, install:

| Tool | Purpose | Where |
|------|---------|-------|
| Node.js 18+ | Runs the generator | nodejs.org |
| rclone | R2 uploads | rclone.org/downloads, then `rclone config` to add the `r2fi` remote with the Cloudflare R2 API token |
| git | Repo + push | git-scm.com plus GitHub credentials |
| wrangler CLI | KV password set | `npm install -g wrangler` then `wrangler login` |
| PowerShell 7 | Scripting | Built into Windows 11 |

Repo path: `C:\Users\flyin\Claude Projects\Landing Page\flyiniris\`.

## Sierra automation

Done: Sierra exports into the FI-Pipeline drop folder and the laptop makes the streams, uploads them and reports to Studio (next section). The old local-transcode paths (wrapper script, GUI, cloud transcode) are retired with the old scripts; see `docs/retired/old-hls-ladder.md`.

## Files to know

| File | Purpose |
|------|---------|
| `delivery/templates/couple-page.html` | Canonical Netflix-style page template. All layout, player, modal, download edits happen here. |
| `delivery/templates/sw.js` | Service worker template. Cache version (`fi-shell-vN`) bumps when the template changes. |
| `delivery/generate-film-page.js` | Node generator. Stamps the template into `films/<slug>/` from the per-couple JSON. |
| `delivery/live/<slug>.json` | Per-couple config. Gitignored. Source of truth for that couple's videos and download password. |
| `C:\Users\flyin\FI-Pipeline\app\hls_ladder.py` | The v2 stream ladder, used by the pipeline and `scripts\reencode_hls_v2.py` (lives in FI-Pipeline, not here). |
| `delivery/workers/video-serve/` | The Cloudflare Worker at video.flyiniris.com. Serves HLS, thumbnails, password-gated downloads. |
| `films/<slug>/` | Generated couple pages. Auto-deploys via Cloudflare Pages on push to main. |

## API-driven shell for a new couple (drop-folder pipeline)

One command makes a video-empty page that fills itself from
`https://api.flyiniris.com/api/delivery/<slug>/videos` at load time:

```powershell
node "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\generate-batch.js" --slug jessica-tyler --names "Jessica & Tyler" --date "September 25, 2026"
```

- Until the slug has a `delivery_video_config` row with videos, the page
  shows "Your films are on the way." Every approved film merged into that
  row appears on the next page load. No regeneration, no push.
- The API base must stay `api.flyiniris.com`: it is in the site CSP
  `connect-src`. `prep.flyiniris.com` is not, so a page pointed there is
  silently blocked and only ever shows its baked videos.
- The page drops API entries it cannot play (category outside highlight,
  teaser, archival, bonus, or `comingSoon: true`) and defaults empty titles
  the same way the generator does ("Teaser Film", "Highlight Film",
  "Story Session Film").
- The command refuses to overwrite a page that still has baked videos.
  Seed that slug's API row first, then rerun with `--force`.
- Downloads still need the password in the PASSWORDS KV (the `wrangler kv key put --remote` line in the happy path; without `--remote`, wrangler 4 only writes to this laptop).
- Many couples at once: `node delivery/generate-batch.js couples.json`
  with an array of `{ slug, coupleNames, weddingDate }`.

### Business (client) pages

Same template in business mode: the client name replaces couple names, the
subtitle replaces the wedding date, and the page never says "wedding".
`--subtitle` defaults to "Films by Flyin' Iris"; `--date` is optional.

```powershell
node "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\generate-batch.js" --slug window-world --client "Window World" --subtitle "Films by Flyin' Iris"
```

In a couples.json list the entry is
`{ "kind": "business", "slug", "clientName", "subtitle", "eventDate" }`.
The film intake Worker accepts a client film with no contact or date
(couple_names = the client name, slug = the client slug), but the phone form
only offers booked couples, so a client film is submitted by Claude for now
(how Window World went in, 2026-10-01).

Event pages for a client: a business config may carry `eventLinks`
(`[{ "title", "href", "subtitle"?, "image"? }]`), rendered as cards between the
hero and the hero films. Window World's config is `delivery/live/window-world.json`;
regenerate it with
`node delivery/generate-batch.js delivery/live/window-world.json`.
The event page itself (films/window-world/honor-flight-golf/) is a static page
built outside this repo (Claude Projects/window-world-honor-flight-golf/build-page.py);
its photos live on the public fi-assets bucket under clients/<slug>/<event>/photos/.

## Photo galleries (board #24)

Pointer level; the pipeline and approve logic live in FI-Pipeline and
iris-automation.

- **Drop:** Sierra drops a gallery folder into the Photos drop folder,
  named `<Names>_<YYYY-MM-DD>` (add `_TEST` for a test). Subfolders become
  chapters (one level). FI-Pipeline reads the originals read-only, makes web
  and thumb copies, uploads everything, and nothing goes live.
- **Approve:** Sean alone gets a text with an approve link. He can fix the
  page address and title, then taps Approve, which publishes the gallery.
  Nobody else is contacted.
- **Where it shows:** a couple's photos appear in the Photos section of their
  film page (`/films/<slug>/#photos`, hidden until approved; every page built
  from the template has it, no config field needed). Business and one-off
  galleries live at `/gallery/<slug>/` (one static page, `gallery/index.html`).
  Shared code: `/fi-photos.js` and `/fi-photos.css`.
- **Routes:** video-serve `/photos/<kind>/<slug>` (see
  `workers/video-serve/README.md`).
- **Passwords:** couple photos use the couple's films password, and one
  unlock on the page covers films and photos; the films `#dl=` link works for
  both. Business galleries get their own random password and their own
  `/gallery/<slug>/#dl=` link, shown to Sean on the approve page only.
- **Downloads:** per photo, per chapter, or all as one zip (a zip over 950
  photos is offered per chapter instead).
- **Originals and the lock:** uploads go to `photo-originals/<gid>/` in
  fi-films (unlocked). Once Sean approves, the laptop copies them to
  `photo-archive/<gid>/`, which an R2 bucket lock rule keeps forever, checks
  every copy, and then deletes the `photo-originals` copy. Downloads read the
  archive first and fall back, so nothing breaks during the move. A rejected
  gallery is never archived; its `photo-originals/<gid>/` can be deleted by
  hand (steps in iris-automation `docs/knowledge/photo-galleries.md`).

## When the template changes

If you edit `delivery/templates/couple-page.html` (layout, player, etc.):

1. Bump the cache version in `delivery/templates/sw.js` (e.g., `v22` -> `v23`).
2. Regenerate every existing couple page:

   ```powershell
   Get-ChildItem "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\live\*.json" | ForEach-Object {
     node "C:\Users\flyin\Claude Projects\Landing Page\flyiniris\delivery\generate-film-page.js" $_.FullName
   }
   ```

3. Commit (template + sw + all regenerated `films/<slug>/` outputs) and push.
4. Couples pick up the new template on next visit (hard reload pulls the bumped SW).

## What to do if a couple says "I can't see my videos"

1. Have them hard-reload: Ctrl+Shift+R on desktop, force-quit and reopen on phone. 90% of "broken" reports clear here (stale service worker).
2. Check the page actually loads: hit `flyiniris.com/films/<slug>/` yourself.
3. Check the worker is alive: `curl -sI https://video.flyiniris.com/couples/<slug>/thumbs/teaser.jpg` should return 200.
4. Check R2 has the files: `rclone lsd r2fi:fi-films/couples/<slug>/hls/`.
5. If the password is the issue: `wrangler kv key get --remote --binding=PASSWORDS <slug>` from `delivery/workers/video-serve/`.

Past gotchas worth knowing about (all fixed in current template, but
useful context if a regression ever appears):

- Hero thumbnails sized too tall before click. Fixed by locking
  `.hero-player-wrap` aspect-ratio at the container level (commit
  `caef290`). Do NOT add `aspect-ratio` or `!important` to the
  `media-player` element itself, that pattern broke playback in v14
  and v17 (commit `97bd3c5` rollback).
- Poster image visible in the player after click, especially in
  fullscreen and Watch the Full Day. Fixed by JS poster-hide in
  `configureHls()` (commit `9edbe5a`).
- Watch the Full Day exiting fullscreen on every clip transition.
  Fixed by keeping the same `<media-player>` element alive across
  advances and only swapping `src` (commit `718bf81`). The `ended`
  event is not a user gesture, so re-requesting fullscreen on a fresh
  element gets rejected by the browser.
