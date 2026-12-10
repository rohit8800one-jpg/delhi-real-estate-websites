# QA report — Best Homes Real Estate · S05 The Daughter's Promise (Phase 3 C01)

Client: Best Homes Real Estate, Delhi · phone +91 96439 30659 ·
story S05, cast north, style fresh_monsoon, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Best Homes Real Estate"; nameboard
  "Best Homes / Real Estate" composited on the dark wooden board in s6 (25 px,
  light cream text, verified full-size and at 390 px phone width — readable);
  loader-sub "THE DAUGHTER'S PROMISE".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same two women recognisable across s1/s2 and shared s3–s6.**
  Teal kurta/rust shawl (daughter) and rust saree/cream shawl (mother) consistent.
  Hands clean. Child (age ~9) only in wholesome homework setting, fully clothed.
- [x] **PASS — No stray AI text.** No logos or watermarks.
- [x] **PASS — Ritual neutral.** Lamp + flowers only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919643930659 / wa.me/919643930659 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 647 KB total (s1 91 KB, s2 108 KB, s3 90 KB,
  s4 133 KB, s5 120 KB, s6 106 KB — all ≤150 KB); story-ring.js 863,630 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 photo frame → sewing window: reads as the next scene inside the frame.
  Outer s1 face whole.
- 2→3 window → signing laptop: clean; nested s3 laptop screen has a black left
  strip (shared-group defect, cosmetic).
- 3→4 laptop → key box: clean.
- 4→5 key box → front door: clean.
- 5→6 door → sewing corner: clean; named board visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S05-north-fresh_monsoon-g1 (status done).
