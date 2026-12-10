# QA report — Bunty Yadav Real Estate · S01 The Happy Family (Phase 3 C01)

Client: Bunty Yadav Real Estate, Delhi · **NO PHONE on file** (clients.csv phone
and whatsapp empty; SITE_CONFIG wa/tel/displayPhone are null, unchanged) ·
story S01, cast north, style documentary_natural, headline H5, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

FLAG: no phone number — the site's call/WhatsApp buttons have no number to
dial. This conflicts with the standing rule (build only for leads with a real
mobile), but the client was assigned in this wave; built as instructed and
flagged here, no number invented. Coordinator: do not pitch until a mobile is
confirmed.

FLAG: the original site has NO #listings section (sections are Hero → About →
Insights → Contact). The transformed site is Hero → Insights → Contact → About.
The demo-listings footer line is present (with "Visuals are representative."
appended), but there are no listing cards on this site. build_site.py's section
check was patched (my own script) to accept the listings-less order.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Step Into Your Future / with Bunty Yadav Real Estate"; nameboard
  "Bunty / Yadav Real / Estate" composited on the wall panel in s6 (32 px,
  dark text, verified full-size and at 390 px phone width — readable);
  loader-sub "THE HAPPY FAMILY".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same couple recognisable across s1/s2 and shared s3–s6.**
  Steel-grey sweater (husband), rust-orange kurta/cream dupatta (wife)
  consistent. Hands clean. Children (shared s6, ages ~8 and ~5) only in
  wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** Floor plans are lines only; no logos or
  watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [ ] **FAIL — Call/WhatsApp unverifiable: no phone on file.** wa/tel/displayPhone
  null in SITE_CONFIG (unchanged from the original site). No number invented.
- [x] **PASS — Hero weight within target.** 521 KB total (s1 92 KB, s2 95 KB, s3 69 KB,
  s4 90 KB, s5 93 KB, s6 82 KB — all ≤150 KB); story-ring.js 695,382 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 notepad → model: reads as the next scene inside the notepad. Outer s1
  faces whole.
- 2→3 model → laptop: clean; nested faces whole.
- 3→4 laptop → front door: clean.
- 4→5 front door → window: clean.
- 5→6 window → sofa: clean; named panel visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S01-north-documentary_natural-g1 (status done).
