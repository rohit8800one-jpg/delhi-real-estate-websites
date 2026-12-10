# QA report — Gola Associates · S05 The Daughter's Promise (phase 3, C02)

Client: Gola Associates, Delhi · phone +91 98681 73928 ·
story S05, cast north, style festive_lights, headline H1, accent #D9A7A0.
Group S05-north-festive_lights-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Find Your Dream Home / with Gola Associates", loader-name as on the original site, loader-sub
  "THE DAUGHTER'S PROMISE". Nameboard: named: rect 552,98,148,124, Liberation Sans Bold 24px, 2 lines (Gola/Associates), light cream text on wood, verified full-size + 390px.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only. The coordinator's live desktop + mobile scroll check
  is still required before this counts as passed.
- [x] **PASS — Same family recognisable across s1–s2 and the shared s3–s6.**
  Per-client character sheet used as reference for s1/s2; outfits match the
  group sheet. Hands and faces clean in all used images; no extra fingers or
  distorted hands visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere
  except the composited nameboard (real client name, by script). Portal
  interiors blank/plain as generated.
- [x] **PASS — Ritual neutral.** No religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices, no RERA
  number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer reads "Demo listings — real
  properties replace them after the owner shares them. Visuals are representative."
  No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  SITE_CONFIG wa/tel/displayPhone as recorded in story.json; links present in
  the call card, visit card, footer where the original site had them.
- [x] **PASS — Hero weight 526 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- Nameboard first attempt used a mis-measured rect (text landed on the wall right of the board) — restored blank and re-composited at the correct rect 552,98,148,124; final render verified full-size + 390px.
- Nested faces in comp1 partly clipped by the portal frame edge (mechanical, as pilot).
- s6 board is small: name at 24px (above the 18px floor), readable but small at phone size.

## Generation log

- Generated: 3 (used 3, wasted 0).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S05-north-festive_lights-g1.
- s1 blank photo frame at exact centre with mother's photo taped to laptop; s2 night window at centre with mother at sewing machine + daughter doing homework. No scene regen needed.
