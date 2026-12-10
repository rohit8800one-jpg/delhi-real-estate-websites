# QA report — Harish Property Dealer In Paharganj · S03 Newlyweds' First Key (phase 3, C02)

Client: Harish Property Dealer In Paharganj, Delhi · phone +91 92139 23366 ·
story S03, cast north, style festive_lights, headline H1, accent #D9A7A0.
Group S03-north-festive_lights-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Find Your Dream Home / with Harish Property Dealer In Paharganj", loader-name as on the original site, loader-sub
  "NEWLYWEDS' FIRST KEY". Nameboard: named: rect 708,188,219,159, Liberation Sans Bold 25px, 3 lines (Harish Property/Dealer In/Paharganj), light cream text, verified full-size + 390px.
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
- [x] **PASS — Hero weight 507 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- Nested faces in comp1 partly clipped by the portal frame edge (mechanical, as pilot).
- s6 nameboard is seen through the window glass (as the story directs); name at 25px in 3 lines, readable but small at phone size.

## Generation log

- Generated: 3 (used 3, wasted 0).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S03-north-festive_lights-g1.
- s1 notepad house sketch at exact centre; s2 blank tablet at centre. Display name is the full 'Harish Property Dealer In Paharganj' everywhere, exact as clients.csv. No regen needed.
