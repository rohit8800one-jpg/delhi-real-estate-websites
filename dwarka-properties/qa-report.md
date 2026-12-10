# QA report — Dwarka Properties · S10 The Growing Family (Phase 3 C01)

Client: Dwarka Properties, Delhi · phone +91 98711 75439 ·
story S10, cast north, style soft_morning_pastel, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Dwarka Properties";
  loader-sub "THE GROWING FAMILY".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same couple recognisable across s1/s2 and shared s3–s6.**
  Soft-blue linen shirt (husband) and pale-yellow salwar-kameez/cream dupatta
  (wife) consistent. Hands clean.
- [x] **PASS — No stray AI text.** No logos or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919871175439 / wa.me/919871175439 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 481 KB total (s1 76 KB, s2 76 KB, s3 71 KB,
  s4 88 KB, s5 74 KB, s6 95 KB — all ≤150 KB); story-ring.js 641,610 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Nameboard — BLANK (wordmark-only fallback)

Shared s6's only blank board is the grey panel on the wall through the window
(rect 719,141,101,138 — 101 px wide). nameboard.py REFUSED: no size >= 18 px
fits "Dwarka Properties" in that rect (exit 2). s6 left blank as shared;
logged in C01-needs_review.csv. Client name still appears in the headline,
loader and SITE_CONFIG.

## Seam verdict (still-image review only)

- 1→2 ultrasound frame → crib window: reads as the next scene inside the
  frame. Outer s1 faces whole.
- 2→3 window → sample-flat door: clean; nested faces whole.
- 3→4 door → tablet screen: clean.
- 4→5 tablet → nursery doorway: clean.
- 5→6 doorway → first steps: clean; s6 board blank (see above).

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S10-north-soft_morning_pastel-g1 (status done).
