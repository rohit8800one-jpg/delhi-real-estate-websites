# QA report — Bhakti Real Estate · S02 From Struggle to Dream (Phase 3 C01)

Client: Bhakti Real Estate, Delhi · phone +91 95555 86666 ·
story S02, cast north, style soft_morning_pastel, headline H3, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard, SITE_CONFIG.**
  Headline "Every Dream Needs / a Home. Bhakti Real Estate"; nameboard
  "Bhakti / Real / Estate" composited on the wooden wall board in s6 (34 px,
  light cream text, verified full-size and at 390 px phone width — readable);
  loader-sub "FROM STRUGGLE TO DREAM".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same man recognisable at three ages across s1/s2 and shared s3–s6.**
  Navy sweater (boy), checked shirt (teen), maroon shirt (adult) consistent.
  Hands clean. Children (ages ~9 and ~16) only in wholesome everyday settings,
  fully clothed.
- [x] **PASS — No stray AI text.** Laptop card is a gold star only; no logos
  or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919555586666 / wa.me/919555586666 in SITE_CONFIG and footer/call card.
- [x] **PASS — Hero weight within target.** 488 KB total (s1 71 KB, s2 71 KB, s3 83 KB,
  s4 125 KB, s5 67 KB, s6 71 KB — all ≤150 KB); story-ring.js 651,554 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Seam verdict (still-image review only)

- 1→2 window → laptop: reads as the next scene inside the window. Nested s2
  teen/mother faces half-cut at paste left edge (pilot-accepted class).
- 2→3 laptop → gate arch: clean; nested s3 adult face half-cut at paste left
  edge (pilot-accepted class).
- 3→4 gate → open palm: clean.
- 4→5 palm → front door: clean.
- 5→6 door → own home: clean; named board visible at 50% scale.
  Shared-group note: s5 palm portal renders as a palm/forearm holding the
  nested scene from below (pre-existing, accepted in group QA).

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S02-north-soft_morning_pastel-g1 (status done).
Note: s2 phone portal substituted with a laptop screen per the task rule
(never a phone for scene 1). The shared group's group.json lives in raw/
rather than the group root — files verified directly.
