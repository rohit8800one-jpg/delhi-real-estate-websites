# QA report — Dwarka Properties Ishant · S03 Newlyweds' First Key (Phase 3 C01)

Client: Dwarka Properties Ishant, Delhi · **NO PHONE** (empty in clients.csv;
SITE_CONFIG wa/tel/displayPhone null, unchanged — do not pitch until a mobile is
confirmed) · story S03, cast north, style fresh_monsoon, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, SITE_CONFIG.**
  Headline "Find Your Dream Home / with Dwarka Properties Ishant";
  loader-sub "NEWLYWEDS' FIRST KEY".
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review only. Coordinator
  live check still required.
- [x] **PASS — Same couple recognisable across s1/s2 and shared s3–s6.**
  Sage-green kurta/cream jacket (husband) and soft-pink salwar-kameez/mint
  dupatta (wife) consistent. Hands clean.
- [x] **PASS — No stray AI text.** No logos or watermarks.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [ ] **FAIL — Call/WhatsApp: NO PHONE.** No phone in clients.csv; no tel:/wa.me
  links invented. Do not pitch until a mobile is confirmed.
- [x] **PASS — Hero weight within target.** 513 KB total (s1 111 KB, s2 93 KB, s3 78 KB,
  s4 86 KB, s5 79 KB, s6 67 KB — all ≤150 KB); story-ring.js 684,930 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches).

## Nameboard — BLANK (wordmark-only fallback)

First nameboard attempt (rect 629,179,232,167, 41 px, lines Dwarka|Properties|
Ishant) rendered on the beige window panel but overlapped the woman's head and
hair, which stand in front of the panel's left half; the remaining visible
strip (~110 px) is too narrow for the 24-char name at >= 18 px. The composite
was reverted to the blank shared s6. Logged in C01-needs_review.csv. Client
name still appears in the headline, loader and SITE_CONFIG.

## Seam verdict (still-image review only)

- 1→2 notepad → loan-desk tablet: reads as the next scene inside the notepad.
  Outer s1 faces whole.
- 2→3 tablet → unit board: clean; nested faces whole.
- 3→4 board → front door: clean.
- 4→5 door → bedroom window: clean.
- 5→6 window → first home: clean; s6 board blank (see above).

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S03-north-fresh_monsoon-g1 (status done).
