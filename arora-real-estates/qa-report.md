# QA report — Arora Real Estates · S09 The Smart Investor (Phase 3 C01)

Client: Arora Real Estates, Delhi · phone +91 98119 40760 ·
story S09, cast north, style soft_morning_pastel, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Arora Real Estates"; nameboard
  "Arora Real Estates" composited on the cream board in s6 (46 px, dark text,
  verified full-size and at 390 px phone width — clearly readable);
  loader-sub "THE SMART INVESTOR".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same family recognisable across s1/s2 and shared s3–s6.**
  Maroon sweater (father) consistent; faces match the character sheet.
  Hands clean. Child (age ~8) only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** Laptop chart is abstract shapes; tablet map has
  no labels; no logos or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere (S09).** No prices, no
  appreciation language, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919811940760 / wa.me/919811940760 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 578 KB total (s1 66 KB, s2 71 KB, s3 101 KB,
  s4 95 KB, s5 115 KB, s6 130 KB — all ≤150 KB); story-ring.js 771,722 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 laptop → tablet: reads as the next scene inside the laptop screen.
  Nested s2 man's face half-cut at paste left edge (pilot-accepted class).
- 2→3 tablet → windshield: clean.
- 3→4 windshield → folder: clean.
- 4→5 folder → binoculars: clean.
- 5→6 binoculars → family overlook: clean; named board clearly visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S09-north-soft_morning_pastel-g1 (status done).
Defect note: s2 fingertips enter the paste zone and are covered by the comp3 paste
(pilot-accepted class, same as S03 group s3 fingers).
