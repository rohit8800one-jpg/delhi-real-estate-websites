# QA report — Delhi Properties · S05 The Daughter's Promise (Phase 3 C01)

Client: Delhi Properties, Delhi · phone +91 88600 72229 ·
story S05, cast north, style golden_hour_cinematic, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Delhi Properties"; nameboard
  "Delhi / Properties" composited on the hanging wooden board in s6 (36 px,
  light cream text, verified full-size and at 390 px phone width — readable);
  loader-sub "THE DAUGHTER'S PROMISE".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same two women recognisable across s1/s2 and shared s3–s6.**
  Teal kurta/cream dupatta (daughter) and maroon saree/gold border (mother)
  consistent. Hands clean.
- [x] **PASS — No stray AI text.** No logos or watermarks.
- [x] **PASS — Ritual neutral.** Lamp only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+918860072229 / wa.me/918860072229 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 530 KB total (s1 90 KB, s2 88 KB, s3 74 KB,
  s4 98 KB, s5 90 KB, s6 92 KB — all ≤150 KB); story-ring.js 707,626 bytes;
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
s3–s6 copied from shared group S05-north-golden_hour_cinematic-g1 (status done).
