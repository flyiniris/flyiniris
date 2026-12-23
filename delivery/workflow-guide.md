# Flyin' Iris: New Couple Delivery Workflow

End-to-end guide for setting up a new couple's film delivery page on flyiniris.com.

**Authoritative spec:** `iris-automation/docs/project-knowledge-2026-05/delivery-page-standard.md`. This guide is the operational walkthrough. The spec governs page shape, schema, and brand rules.

## How it all fits together

```
┌─────────────────────────────────────────────────────────────┐
│                    flyiniris.com                             │
│                  (Cloudflare Pages)                          │
│                                                             │
│  /                     → Main website (index.html)          │
│  /films/amanda-boris/  → Couple page (generated HTML)       │
│  /films/<slug>/        → Any new couple                     │
│                                                             │
│  Auto-deploys from GitHub main branch                       │
└─────────────────────────────────────────────────────────────┘
         │ streams video from ↓
┌─────────────────────────────────────────────────────────────┐
│              fi-video-serve Worker                           │
│     (video.flyiniris.com)                                    │
│                                                             │
│  Handles:                                                   │
│  - HLS streaming (v2 ladder: 480p to 4K, 4K HEVC)           │
│  - Thumbnail serving                                        │
│  - Password auth (JWT tokens)                               │
│  - Full-resolution MP4 downloads (after auth)               │
│  - CORS headers for cross-origin playback                   │
└─────────────────────────────────────────────────────────────┘
         │ reads files from ↓
┌─────────────────────────────────────────────────────────────┐
│              fi-films R2 bucket                              │
│                                                             │
│  couples/<slug>/                                            │
│    hls/<video-id>/master.m3u8        ← HLS playlist         │
│    hls/<video-id>/480p/ 720p/ 1080p/ 4k/ 4k-hevc/  ← rungs  │
│    originals/<video-id>.mp4          ← Full-res downloads   │
│    thumbs/<video-id>.jpg             ← Sierra-curated thumb │
└─────────────────────────────────────────────────────────────┘
```

**The flow:** couple visits page, Vidstack player requests HLS from Worker, Worker fetches from R2, streams adaptive video. For downloads, couple enters password, Worker validates against KV and serves the original MP4.

## Step-by-step: adding a new couple

### Step 1: Prepare source files

Organize the edited MP4s in a folder with clean, URL-safe filenames:

```
C:\Videos\rachel-brandon\
  highlight.mp4
  teaser.mp4
  ceremony.mp4
  speeches.mp4
  first-dance.mp4
```

**Naming rules:**
- Lowercase, hyphens for spaces.
- No special characters (`& ' ( )` etc.).
- These filenames become the video ids used everywhere.

### Step 2: Create the couple config JSON

Real configs live in `delivery/live/<slug>.json` (gitignored). Copy the sample:

```bash
cp delivery/sample/amanda-boris.json delivery/live/rachel-brandon.json
```

Edit:

```json
{
  "slug": "rachel-brandon",
  "coupleNames": "Rachel & Brandon",
  "weddingDate": "October 12, 2024",
  "password": "k7pm-x3qd-9hrt",
  "videos": [
    {
      "id": "teaser",
      "title": "Teaser",
      "category": "teaser",
      "duration": "0:00",
      "order": 0,
      "hero": true
    },
    {
      "id": "highlight",
      "title": "Rachel & Brandon's Wedding",
      "category": "highlight",
      "duration": "0:00",
      "order": 1
    },
    {
      "id": "ceremony",
      "title": "Ceremony",
      "category": "archival",
      "duration": "0:00",
      "order": 2
    }
  ]
}
```

**Notes:**
- `slug` is the URL path: `flyiniris.com/films/rachel-brandon`.
- `id` must match the MP4 filename without `.mp4`.
- `duration` set to "0:00" initially. Fill it from ffprobe on the FINAL.
- Up to 5 videos may have `hero: true`. Convention: teaser plus highlight at minimum; add story-session if delivered.
- `password` is what the couple enters to unlock downloads. Never build it from the couple's names, initials, wedding date or slug: all of those are printed on the public page (2026-06-09 audit; board #65). Let Studio generate a random one (see Step 5), or use a random value like `k7pm-x3qd-9hrt`.
- `category` must be one of: `highlight`, `teaser`, `archival`, `bonus`.

### Step 3 and 4: Streams and R2 upload (FI-Pipeline)

Streams are made by FI-Pipeline, never by scripts in this repo (old ones retired 2026-12-04, see `docs/retired/old-hls-ladder.md`). Since 2026-12-04 the drop-folder pipeline (`C:\Users\flyin\FI-Pipeline\app\pipeline.py`: streams, R2 upload of streams + original + thumbnail, report to Studio) writes the v2 ladder for every new film; the ladder lives once in `FI-Pipeline\app\hls_ladder.py`. Old films are moved with `FI-Pipeline\scripts\reencode_heavy_night.py`, or `scripts\reencode_hls_v2.py <slug> <work_dir> <video_id>=<FINAL.mp4>` (uploads to `couples/<slug>/hls/<video_id>/v2/` and checks it) + `scripts\promote_v2_in_place.py`. The ladder is the TV-proven v2: 480p, 720p, 1080p, 4K H.264 plus 4K HEVC fMP4, capped VBR, fixed 6 s pieces, measured BANDWIDTH and CODECS; a 4K peak over 31 Mbps or a piece over 7 s fails the film.

Result in `fi-films`: `couples/<slug>/hls/<video_id>/` (master.m3u8 plus one folder per rung), `couples/<slug>/originals/<video_id>.mp4`, `couples/<slug>/thumbs/<video_id>.jpg`.

### Step 5: Set the download password

The couple's download password lives in Cloudflare KV.

Preferred (board #65): Studio generates it. POST /api/studio/delivery/<slug>/password with an empty body stores a random password and returns a signed download link (https://flyiniris.com/films/<slug>/#dl=<key>). Send the couple that link: it unlocks downloads with no typing. The password itself is never shown. GET /api/studio/delivery/<slug>/download-link gives the link again later, for any couple, old passwords included.

By hand (only if Studio is unavailable), with a random value, never initials plus date:

```bash
cd delivery/workers/video-serve
wrangler kv key put --remote --binding=PASSWORDS "rachel-brandon" "k7pm-x3qd-9hrt"
```

(Note: modern wrangler 4.x uses `kv key` with a space, not the older `kv:key` colon form. The colon form silently fails on current wrangler. `--remote` is required: without it wrangler 4 reads and writes a pretend store on this laptop, and the live password never changes.)

The key is the couple slug. The value is the password from the config JSON.

Alternatively via the Cloudflare REST API:

```bash
curl -X PUT \
  "https://api.cloudflare.com/client/v4/accounts/<account-id>/storage/kv/namespaces/<namespace-id>/values/rachel-brandon" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: text/plain" \
  --data "rb101224"
```

The KV namespace id is in `delivery/workers/video-serve/wrangler.toml` under `[[kv_namespaces]]`.

### Step 6: Generate the couple page

```bash
node delivery/generate-film-page.js delivery/live/rachel-brandon.json
```

This creates:
- `films/rachel-brandon/index.html`, the couple page.
- `films/rachel-brandon/manifest.json`, the PWA manifest.
- `films/rachel-brandon/sw.js`, the service worker.

The generator validates the config strictly. If it fails, every error is listed in one shot. Fix the config and re-run.

### Step 7: Deploy

```bash
git add films/rachel-brandon/
git commit -m "Add Rachel & Brandon film delivery page"
git push
```

Cloudflare Pages auto-deploys from the main branch. The page is live at `flyiniris.com/films/rachel-brandon/` within roughly a minute.

### Step 8: Verify

Test everything before sending the link to the couple:

- [ ] Page loads at `flyiniris.com/films/rachel-brandon/`.
- [ ] Featured video plays with adaptive quality.
- [ ] All collection videos play in the modal.
- [ ] Thumbnails load for every video.
- [ ] Download password works (enter password, unlock, download).
- [ ] Chromecast icon appears on supported devices.
- [ ] AirPlay works on Safari/iOS.
- [ ] Page installs as PWA on phone (Add to Home Screen).

## Quick reference commands

### Verify files in R2

```bash
# List all videos for a couple
rclone lsd r2fi:fi-films/couples/rachel-brandon/hls/

# Check a specific video's segments
rclone ls r2fi:fi-films/couples/rachel-brandon/hls/highlight/1080p/

# Test HLS through the Worker
curl -s "https://video.flyiniris.com/couples/rachel-brandon/hls/highlight/master.m3u8"
```

### Add a video to an existing couple

1. Sierra drops the export in the FI-Pipeline drop folder (or, for an old film, `FI-Pipeline\scripts\reencode_hls_v2.py` then `promote_v2_in_place.py`). That makes and uploads the streams.
2. Upload the original: `rclone copy <video>.mp4 r2fi:fi-films/couples/<slug>/originals/` (the pipeline already does this).
3. Upload the thumbnail: `rclone copy <video-id>.jpg r2fi:fi-films/couples/<slug>/thumbs/` (the pipeline already does this).
4. Add the video entry to `delivery/live/<slug>.json`.
5. Re-generate the page (Step 6 above).
6. Commit and push.

### Remove a video from a couple

1. Delete HLS: `rclone purge r2fi:fi-films/couples/<slug>/hls/<video-id>/`.
2. Delete original: `rclone delete r2fi:fi-films/couples/<slug>/originals/<video-id>.mp4`.
3. Delete thumbnail: `rclone delete r2fi:fi-films/couples/<slug>/thumbs/<video-id>.jpg`.
4. Remove the entry from `delivery/live/<slug>.json`.
5. Re-generate the page and push.

### Change a couple's download password

```bash
cd delivery/workers/video-serve
wrangler kv key put --remote --binding=PASSWORDS "<slug>" "<new-random-password>"
```

Update the password in `delivery/live/<slug>.json` to keep the local source aligned with KV. The config file is gitignored so the new password stays local. Changing the password revokes every signed download link sent for the old one, so send the couple a fresh link. Studio does the same with POST .../password and `{"rotate": true}`.

## Playback features

Every couple page includes:
- **Adaptive HLS streaming**, the v2 ladder (480p, 720p, 1080p, 4K H.264, 4K HEVC for TVs and iPhones) from FI-Pipeline. Player picks the right rung based on connection and viewport.
- **Chromecast**, cast to any Chromecast-enabled TV.
- **AirPlay**, cast to Apple TV from Safari/iOS.
- **Quality selector**, manual quality override in player controls.
- **Fullscreen and PiP**, picture-in-picture for multitasking.
- **Keyboard shortcuts**, space to pause, arrows to seek, F for fullscreen.
- **PWA**, installable as a phone app via Add to Home Screen.
- **Password-gated downloads**, full-resolution MP4s behind a simple password.
- **Film grain overlay**, cinematic look matching Flyin' Iris branding.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Video shows loading spinner forever | Check HLS files exist in R2: `rclone ls r2fi:fi-films/couples/<slug>/hls/<video-id>/`. |
| Thumbnail missing (dark placeholder) | Upload thumbnail: `rclone copy <id>.jpg r2fi:fi-films/couples/<slug>/thumbs/`. |
| Download password not working | Verify KV value: `wrangler kv key get --remote --binding=PASSWORDS <slug>`. |
| Chromecast not showing | Must be on same Wi-Fi as Cast device. Only works in Chrome. |
| Page not updating after push | Hard refresh (`Ctrl+Shift+R`). Cloudflare Pages can take 1 to 2 min. |
| rclone upload fails | Check remote: `rclone lsd r2fi:fi-films/`. If auth error, re-run `rclone config`. |
| Generator rejects config | Read every error printed. Common: deprecated `names`/`date`/`photos`/`featured` fields, invalid category, slug not lowercase-hyphen. See spec Section 5. |
