# Retired: the old HLS ladder scripts (delivery/scripts)

Retired 2026-12-04 on Sean's order ("one current way, old ways deleted"). This folder is never served (`_redirects` sends `/docs/*` to `/`).

## What the old way did
Each script downloaded or took a film MP4, cut it into HLS on the laptop and copied it to R2 `fi-films/couples/<slug>/hls/<video_id>/`.
- Ladder: two rungs only, `4k/` + `1080p/` (a sub-4K source got `1080p/` only, or a source-res rung).
- Main encoder (transcode.ps1/.sh, process-video.ps1, pull-films-2026-06-09.ps1): `h264_nvenc -preset p7 -cq 18` (4K, AAC 192k) and `-cq 20` (1080p, AAC 128k), `-hls_time 6 -hls_playlist_type vod`, `segment_%03d.ts`.
- Older variants: batch-upload-gpu.ps1 and batch-remaining.ps1 `h264_nvenc -rc constqp -qp 18 / 20`; batch-upload.ps1 `libx264 -preset slow -crf 18 / 20`; qsv-story-2026-06-09.ps1 1080p-only `h264_qsv -global_quality 20` with a `libx264 -crf 18` fallback.
- No bitrate cap, no fixed keyframes (scene cuts decided where pieces ended), each rung cut on its own.
- `master.m3u8` written by hand with hardcoded `BANDWIDTH=15000000` (4K) and `5000000` (1080p), no CODECS.
- upload.ps1/.sh copied that output plus originals and thumbnails to R2; vimeo-ingest.ps1 pulled a Vimeo source and chained transcode.ps1 + upload.ps1.

## Files removed (last commit that still had each)
| File | Last commit |
|---|---|
| delivery/scripts/transcode.ps1 | 0ce5034 |
| delivery/scripts/transcode.sh | 59c73a0 |
| delivery/scripts/batch-upload.ps1 | 886e222 |
| delivery/scripts/batch-upload-gpu.ps1 | 886e222 |
| delivery/scripts/batch-remaining.ps1 | 886e222 |
| delivery/scripts/process-video.ps1 | 886e222 |
| delivery/scripts/qsv-story-2026-06-09.ps1 | 9cf2805 |
| delivery/scripts/pull-films-2026-06-09.ps1 | 9cf2805 |
| delivery/scripts/upload.ps1 | ad6f87f |
| delivery/scripts/upload.sh | a2c33db |
| delivery/scripts/vimeo-ingest.ps1 | aef522c |

Restore one for reference with `git show <commit>:<path>`. Never run them again.

## Why it was replaced
TV and phone playback stuttered and froze. The 4K rung actually ran about 45 to 100+ Mbps (cq 18 has no cap) while the master advertised 15 Mbps, so players picked 4K on links that could not carry it. Pieces ran up to 16 s instead of 6, and the rungs were cut at different points, so switching quality stalled. Roku AirPlay jammed until the TV restarted, and TVs rejected 4K H.264. Proof and history: iris-automation `docs/knowledge/film-tv-playback-handoff.md`.

## Where the current way lives (the only way)
- Ladder (the one copy): `C:\Users\flyin\FI-Pipeline\app\hls_ladder.py` (`RUNGS`, `ladder_args()`, `finish()`), imported by `scripts\reencode_hls_v2.py`: 480p, 720p, 1080p, 4K H.264 plus 4K HEVC fMP4 (`hvc1`), capped VBR (`-b:v` / `-maxrate` / `-bufsize`), fixed 6 s pieces (`-g` = 6 x fps, `-no-scenecut`, `-forced-idr`), measured BANDWIDTH, AVERAGE-BANDWIDTH, CODECS, FRAME-RATE. Fails a film on a 4K peak over 31 Mbps, a piece over 7 s, or a length off the FINAL by more than 1 s.
- New films: since 2026-12-04 the FI-Pipeline drop folder (`FI-Pipeline\app\pipeline.py`) writes the v2 ladder for every new film. FI-Pipeline's own retired note: `FI-Pipeline\docs\retired\old-hls-ladder.md`.
- Old films re-encoded in place: `FI-Pipeline\scripts\reencode_heavy_night.py`; a verified `v2/` copy moved into the normal folder: `FI-Pipeline\scripts\promote_v2_in_place.py`.

Kept here (not encoders): `pull-vimeo-thumbs.ps1`, `upscale-thumb.ps1`, `rename-r2.ps1/.sh`, the page generators and `delivery/workers/video-serve/`.
