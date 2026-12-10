# QA report — Bhagwatee Properties · S04 A Gift for Parents (Phase 3 C01)

Client: Bhagwatee Properties, Delhi · phone +91 98100 78268 ·
story S04, cast north, style documentary_natural, headline H2, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Your Story Begins / with Bhagwatee Properties"; nameboard
  "Bhagwatee / Properties" composited on the blank wall board in s6 (33 px,
  dark text, verified full-size and at 390 px phone width — readable);
  loader-sub "A GIFT FOR PARENTS".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same three people recognisable across s1/s2 and shared s3–s6.**
  Navy sweater (son), beige kurta/brown shawl (father), maroon/cream shawl
  (mother) consistent. Hands clean.
- [x] **PASS — No stray AI text.** No logos or watermarks. The old family photo
  frame in s6 was left untouched (never used as a nameboard surface).
- [x] **PASS — Ritual neutral.** No religious iconography (prayer-corner door in
  s5 kept neutral per playbook default).
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919810078268 / wa.me/919810078268 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 550 KB total (s1 71 KB, s2 95 KB, s3 93 KB,
  s4 106 KB, s5 89 KB, s6 96 KB — all ≤150 KB); story-ring.js 733,494 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 laptop → old window: reads as the next scene inside the laptop screen.
  Nested s2 mother's face half-cut at paste right edge (pilot-accepted class).
- 2→3 window → model gate: clean; nested s3 son's face half-cut at paste left
  edge (pilot-accepted class).
- 3→4 model gate → windshield: clean.
- 4→5 windshield → prayer-corner door: clean.
- 5→6 door → dinner: clean; named board visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S04-north-documentary_natural-g1 (status done).
Note: s1 phone portal substituted with a laptop screen per the task rule
(never a phone for scene 1).
