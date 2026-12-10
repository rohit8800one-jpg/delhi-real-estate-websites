# QA report — N.B. Properties · S08 The Weekend Escape (phase 3, C02)

Client: N.B. Properties, Delhi · phone 01145163327 ·
story S08, cast north, style golden_hour_cinematic, headline H2, accent #D9A7A0.
Group S08-north-golden_hour_cinematic-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Your Story Begins / with N.B. Properties", loader-name as on the original site, loader-sub
  "THE WEEKEND ESCAPE". Nameboard: named: rect 888,324,124,112, Liberation Sans Bold 22px, 2 lines (N.B./Properties), light cream text on wood signboard, verified full-size.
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
- [x] **PASS — Hero weight 731 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- Nested faces in comp1 partly clipped by the portal frame edge (mechanical, as pilot).
- s6 signboard is small: name at 22px in 2 lines (N.B./Properties), readable full-size, small at phone size.
- Landline only (01145163327) — no mobile, no WhatsApp; SITE_CONFIG phone values kept as-is, nothing invented.

## Generation log

- Generated: 3 (used 3, wasted 0).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S08-north-golden_hour_cinematic-g1.
- s1 windshield showing city traffic at exact centre; s2 side-view mirror reflecting green fields. Headline H2 (Your Story Begins). No regen needed.
