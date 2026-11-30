# CB Edit Desk

Cauvery Business internal tool that writes video editing briefs for Claude. Runs offline in Chrome / Edge.

- `index.html` - the app (always the latest version)
- `CB_Edit_Desk_vX.Y.html` - record copy of each version
- `sw.js`, `manifest.webmanifest`, icons - offline install
- `_Common/SFX` - shared sound effects

## v6.1 (30 Nov 2026)
- Educational Short: 17 new visual styles - 3D studio, 3D gallery, isometric 3D, 3D elevator, 3D pizza, 3D gauges, trading terminal, dashboard, phone app, conveyor, calendar, blueprint, newspaper, VIP invitation, tug-of-war, scoreboard, journey map
- Series from a lesson document (e.g. Share Market Basics): propose the topic list first and wait for approval; facts current as on the day, date noted in credits
- One ElevenLabs take per video; short takes stretched to ~40 s (lead-in, pauses, recap card); auto-timing pipeline (spec.json, pipe.sh) in the brief

## v6.0 (30 Nov 2026)
- New type **Educational Short (voice + animation, no camera)**: 40–50 s vertical explainer of one glossary term
- Visual style picker (Claude picks / cartoon / chalkboard / kinetic typography / infographic cards) — vary the style between videos
- Brief covers the Tamil script (English full forms), the ElevenLabs "Elangovan CB" voice, the shared animation engine (`Video Editor/scripts/edu`), channel layout, sound, and checks before delivery

## v5.9 (30 Nov 2026)
- Optional 4K output (upscaled from HD at the final export; other platforms stay 1080p)
- Platform requirements in the brief: YouTube, Shorts, Instagram, Facebook, LinkedIn, X, Stories, WhatsApp, podcasts, plus a posting pack per platform
- Market snapshot removed from Shorts, Reels and Stories; office field hidden when there is no opening
