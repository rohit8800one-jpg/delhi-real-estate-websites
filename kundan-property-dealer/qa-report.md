# QA report — Kundan Property Dealer · S04 A Gift for Parents (phase 3, C02)

Client: Kundan Property Dealer, Delhi · phone +91 98100 02632 ·
story S04, cast north, style festive_lights, headline H1, accent #D9A7A0.
Group S04-north-festive_lights-g1 (shared s3–s6). Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, nameboard.** Headline
  "Find Your Dream Home / with Kundan Property Dealer", loader-name as on the original site, loader-sub
  "A GIFT FOR PARENTS". Nameboard: named: rect 664,106,130,113, Liberation Sans Bold 27px, 3 lines (Kundan/Property/Dealer), light cream text on framed board, verified full-size (2nd attempt).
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
- [x] **PASS — Hero weight 584 KB (target ≤ 1.2 MB), each scene ≤ 150 KB.**
- [x] **PASS — Pixel-diff 0 for all 5 composite pastes** (composite.py asserts).
- [ ] **Not checked here — Reduced-motion and no-WebGL fallbacks.** Engine is
  the fixed shared story-engine.js; fallback behaviour unchanged from pilot.

## Defects / notes

- s1 v1 wasted: parents rendered physically in the room instead of on the laptop screen; v2 fixed (son alone, parents blurred on screen).
- Nameboard first attempt used a mis-measured rect (text spilled right of the board) — restored blank, re-measured from an enlarged crop, re-composited at rect 664,106,130,113.
- Nested faces in comp1 partly clipped by the portal frame edge (mechanical, as pilot).

## Generation log

- Generated: 5 (used 4, wasted 1).
  Per-client: character sheet + s1 + s2. Shared: s3–s6 from S04-north-festive_lights-g1.
- s1 v2 laptop screen shows parents' blurred faces, no UI/text; s2 window at centre with parents in old house. No s2 regen. Headline H1.
