# QA report — Billu Property Dealer · S09 The Smart Investor (Phase 3 C01)

Client: Billu Property Dealer, Delhi · phone +91 98999 98632 ·
story S09, cast north, style fresh_monsoon, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Billu Property Dealer"; nameboard
  "Billu Property / Dealer" composited on the balcony white board in s6 (45 px,
  dark text, verified full-size and at 390 px phone width — clearly readable);
  loader-sub "THE SMART INVESTOR".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same family recognisable across s1/s2 and shared s3–s6.**
  Navy shirt (father), sage-green/cream dupatta (mother), yellow frock/grey
  cardigan (daughter) consistent. Hands clean. Child (age ~8) only in wholesome
  everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** Charts and map are abstract shapes only.
  No logos or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919899998632 / wa.me/919899998632 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 637 KB total (s1 102 KB, s2 107 KB, s3 106 KB,
  s4 85 KB, s5 123 KB, s6 116 KB — all ≤150 KB); story-ring.js 849,950 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 laptop → tablet: reads as the next scene inside the laptop screen.
  Outer s1 face whole.
- 2→3 tablet → windshield: clean; nested s3 father face half-cut at paste left
  edge (pilot-accepted class). The shared s4 folder scene carries a small
  family photo inset inside the document folder (pre-existing shared-group
  content, visible in comp2's nesting).
- 3→4 windshield → folder: clean.
- 4→5 folder → binoculars: clean.
- 5→6 binoculars → balcony: clean; named board visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S09-north-fresh_monsoon-g1 (status done).
