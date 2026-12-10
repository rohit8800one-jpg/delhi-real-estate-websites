# QA report — Delhi Homes Realty · S08 The Weekend Escape (Phase 3 C01)

Client: Delhi Homes Realty, Delhi · phone +91 99992 63539 ·
story S08, cast north, style documentary_natural, headline H3, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Every Dream Needs / a Home. Delhi Homes Realty"; nameboard
  "Delhi / Homes / Realty" composited on the plot marker board in s6 (27 px,
  dark text, verified full-size and at 390 px phone width — readable);
  loader-sub "THE WEEKEND ESCAPE".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same family recognisable across s1/s2 and shared s3–s6.**
  Sand linen shirt (father), sage kurta/cream dupatta (mother), mustard dress
  with denim jacket (daughter) consistent. Hands clean. Child (age ~7) only in
  wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No logos or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919999263539 / wa.me/919999263539 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 724 KB total (s1 91 KB, s2 108 KB, s3 140 KB,
  s4 138 KB, s5 115 KB, s6 132 KB — all ≤150 KB; s3/s4/s6 compressed at q=70/76 to
  fit); story-ring.js 965,386 bytes; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 windshield → mirror: reads as the next scene inside the windshield.
  Nested s2 father face half-cut at paste left edge (pilot-accepted class).
- 2→3 mirror → plot gate: clean; nested faces whole.
- 3→4 gate → marker board: clean.
- 4→5 marker board → telescope: clean.
- 5→6 telescope → charpai: clean; named board visible at 50% scale.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S08-north-documentary_natural-g1 (status done).
