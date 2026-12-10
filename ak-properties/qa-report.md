# QA report — AK Properties · S05 The Daughter's Promise (Phase 3 C01)

Client: AK Properties, Delhi · phone +91 81785 49767 ·
story S05, cast north, style documentary_natural, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with AK Properties"; nameboard "AK / Properties"
  composited on the brass plaque in s6 (22 px, dark text, verified full-size and
  at 390 px phone width — still readable); loader-sub "THE DAUGHTER'S PROMISE".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same two women recognisable across s1/s2 and shared s3–s6.**
  Rust kurta/cream shawl (daughter) and navy/grey shawl (mother) consistent.
  Hands clean. Child (age ~9) only in wholesome homework setting, fully clothed.
- [x] **PASS — No stray AI text.** Sticky notes are illegible marks only; no logos
  or watermarks. s3 laptop-screen right strip black/empty (pre-existing shared
  group defect, cosmetic).
- [x] **PASS — Ritual neutral.** Lamp + flowers only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+918178549767 / wa.me/918178549767 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 494 KB total (s1 73 KB, s2 100 KB, s3 80 KB,
  s4 83 KB, s5 91 KB, s6 66 KB — all ≤150 KB); story-ring.js 658,706 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 laptop photo → sewing window: reads as the next scene inside the laptop
  screen. Outer s1 face whole.
- 2→3 window → signing laptop: paste extends slightly below the window sill onto
  the wall (minor); nested s3 daughter's face half-cut at paste left edge
  (pilot-accepted class).
- 3→4 laptop → key box: clean.
- 4→5 key box → front door: clean.
- 5→6 door → kitchen hug: paste overlaps the wall above the door opening (door
  smaller than the 50% paste zone — shared-group defect, minor); named plaque
  visible at 50% scale inside.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S05-north-documentary_natural-g1 (status done).
