# QA report — A. M. Builders and Property Dealers · S03 Newlyweds' First Key (Phase 3 C01)

Client: A. M. Builders and Property Dealers, Delhi · phone +91 90500 00809 ·
story S03, cast north, style documentary_natural, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (BUILD ONLY).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, SITE_CONFIG.** Headline
  "Find Your Dream Home / with A. M. Builders and Property Dealers"; loader-sub
  "NEWLYWEDS' FIRST KEY". Nameboard BLANK (see below) — wordmark-only fallback.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path;
  site uses text wordmark. No logo invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe possible from
  this build (no browser in this subagent); still-image review of the 5 composited
  scenes only. Coordinator live check still required.
- [x] **PASS — Same couple recognisable across s1/s2 and shared s3–s6.** Navy
  sweater + teal kurta/cream shawl consistent; faces match the character sheet.
  Hands clean; no extra fingers visible. No children in this story.
- [x] **PASS — No stray AI text.** Notepad sketch is plan lines only; tablet screen
  shows a plain interior; s3 board has faint illegible scribble (pre-existing shared
  group defect, not readable as words). No logos/watermarks.
- [x] **PASS — Ritual neutral.** Sweets + lit lamp only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere.** No prices, no RERA.
- [x] **PASS — Footer disclaimer present.** "Demo listings — real properties replace
  them after the owner shares them. Visuals are representative." No RERA anywhere.
- [~] **PARTIAL — Call/WhatsApp verified in markup, not live-clicked.**
  tel:+919050000809 / wa.me/919050000809 in SITE_CONFIG (wa/tel 919050000809,
  displayPhone +91 90500 00809) and footer/call card.
- [x] **PASS — Hero weight within target.** 465 KB total (s1 78 KB, s2 81 KB, s3 80 KB,
  s4 86 KB, s5 75 KB, s6 65 KB — all ≤150 KB); story-ring.js 620,826 bytes;
  `node --check story-ring.js` OK. All 5 PIL composites pixel-diff 0.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies).

## Seam verdict (still-image review only)

- 1→2 notepad → tablet: reads as the next scene inside the sketch. Outer s1 faces
  whole; nested s2 man's face half-cut at the paste's left edge (same accepted
  edge-cut class as the pilot).
- 2→3 tablet → master-plan board: clean; board frames the paste.
- 3→4 board → front door: clean; ribbon key intact below the paste.
- 4→5 door → bedroom window: clean; paste extends slightly below the window sill
  onto the wall (pre-existing shared-group defect, minor).
- 5→6 window → dancing couple: clean; no face sliced.

## Nameboard

Shared s6's only blank board is a small framed rectangle on the window
(~140×85 px, inner ~120×70 px). "A. M. Builders and Property Dealers" (35 chars)
cannot fit at the ≥18 px minimum font — left blank, wordmark-only fallback.
Logged in C01-progress.json.

## Images

Generated 3, used 3, wasted 0: character-sheet.webp, s1.webp, s2.webp (all first-pass).
s3–s6 copied from shared group S03-north-documentary_natural-g1 (status done).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept).
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to the
  backup; chapters replaced with the 3 story chapters; brand (#101A35 / #D9A7A0),
  story (S03 / north / documentary_natural) and 6 scenes added.
- Hero initial text = chapter 1; Next card = scene 2 (The Loan Desk / Planning it
  together); loader-sub = NEWLYWEDS' FIRST KEY.
- Section order now listings → insights → contact → about (verified by id order).
- No RERA; no prices.
