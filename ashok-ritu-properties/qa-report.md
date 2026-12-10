# QA report — Ashok Ritu Properties · S11 First Salary, First Flat (Phase 3 C01)

Client: Ashok Ritu Properties, Delhi · phone +91 81780 78811 ·
story S11, cast north, style documentary_natural, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Ashok Ritu Properties"; nameboard
  "Ashok Ritu / Properties" composited on the corkboard in s6 (39 px, dark text,
  verified full-size and at 390 px phone width — clearly readable);
  loader-sub "FIRST SALARY, FIRST FLAT".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same young man recognisable across s1/s2 and shared s3–s6.**
  Charcoal sweater consistent; faces match the character sheet. Hands clean.
- [x] **PASS — No stray AI text.** Laptop card is a green tick only; no logos
  or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+918178078811 / wa.me/918178078811 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 455 KB total (s1 78 KB, s2 95 KB, s3 40 KB,
  s4 55 KB, s5 79 KB, s6 107 KB — all ≤150 KB); story-ring.js 606,786 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 laptop → PG window: reads as the next scene inside the laptop screen.
  Outer s1 face whole.
- 2→3 window → mirror: the s3 mirror is smaller than the 50% paste zone, so the
  paste overlaps the wall around the mirror (shared-group defect, visible
  rectangle edges); nested standing man's face half-cut at paste left edge
  (pilot-accepted class).
- 3→4 mirror → laptop: clean.
- 4→5 laptop → front door: clean.
- 5→6 door → housewarming: clean; named corkboard visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S11-north-documentary_natural-g1 (status done).
Note: s1 phone portal substituted with a laptop screen per the task rule
(never a phone for scene 1).
