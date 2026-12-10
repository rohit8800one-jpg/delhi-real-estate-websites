# QA report — Femstay Saket · S07 Three Generations, One Roof (phase 3, C02)

Client: Femstay Saket, Delhi · phone +91 84339 95577 ·
story S07, cast north, style golden_hour_cinematic, headline H1, accent #D9A7A0.
Group S07-north-golden_hour_cinematic-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Find Your Dream Home / with Femstay Saket", loader-name as on the original site, loader-sub
  "THREE GENERATIONS, ONE ROOF". Nameboard: named: rect 97,125,336,190, Liberation Sans Bold 72px, 2 lines (Femstay/Saket), light cream text on wood, verified full-size.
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
- [x] **PASS — Hero weight 783 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- Character sheet v1 came back landscape 1920x1280 with grandfather and children outside the centre-crop — wasted; one regen (3x2 grid, square) fixed it, all six members present.
- Nested faces in comp1 partly clipped by the portal frame edge (mechanical, as pilot).

## Generation log

- Generated: 4 (used 3, wasted 1).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S07-north-golden_hour_cinematic-g1.
- s1 crayon house drawing at exact centre; s2 plan sheet at centre; comp1 chain reads drawing > plan > garden > heirloom > dinner > terrace. No scene regen needed.
