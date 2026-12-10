# QA report — Bharija and Associates · S09 The Smart Investor (Phase 3 C01)

Client: Bharija and Associates, Delhi · phone +91 92113 09250 ·
story S09, cast north, style festive_lights, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Bharija and Associates"; nameboard
  "Bharija and / Associates" composited on the balcony wall board in s6 (49 px,
  dark text, verified full-size and at 390 px phone width — clearly readable);
  loader-sub "THE SMART INVESTOR".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same family recognisable across s1/s2 and shared s3–s6.**
  Green kurta/cream jacket (father), rust-gold saree (mother), saffron kurta
  (son) consistent. Hands clean. Child (age ~9) only in wholesome everyday
  settings, fully clothed.
- [x] **PASS — No stray AI text.** Charts and map are abstract shapes only.
  No logos or watermarks.
- [x] **PASS — Ritual neutral.** Marigolds and fairy lights only; no religious
  iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919211309250 / wa.me/919211309250 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 603 KB total (s1 81 KB, s2 97 KB, s3 101 KB,
  s4 89 KB, s5 122 KB, s6 113 KB — all ≤150 KB); story-ring.js 804,510 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 laptop → tablet: reads as the next scene inside the laptop screen.
  Outer s1 face whole.
- 2→3 tablet → windshield: clean; nested s3 son's face half-cut at paste left
  edge (pilot-accepted class).
- 3→4 windshield → folder: clean.
- 4→5 folder → binoculars: clean.
- 5→6 binoculars → balcony: clean; named board visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S09-north-festive_lights-g1 (status done).
