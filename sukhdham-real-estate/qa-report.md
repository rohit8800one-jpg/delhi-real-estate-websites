# QA report — Sukhdham Real Estate · S06 The NRI Returns (Phase 3, worker C04)

Client: Sukhdham Real Estate, Delhi, Delhi · phone +91 95557 68604 ·
story S06, cast north, style festive_lights, headline H4, accent #D98E32.
Built 2026-12-10. No push (coordinator pushes). Shared group S06-north-festive_lights-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Home Is Where / Sukhdham Real Estate Takes You", loader-name wordmark unchanged, loader-sub
  "THE NRI RETURNS". Nameboard: NAMED — blank white board on the wall, right side; inner rect 837,204,129,302; lines Sukhdham|Real|Estate at 22px Liberation Sans Bold, dark text; verified at full size and at 390px (readable)..
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** s1–s2 generated
  from a per-client character sheet derived from the shared group's sheet; the
  shared s3–s6 family matches the group sheet. Faces vary slightly scene to
  scene, as in every sample — same people, not identical renders.
  Hands and faces clean in all used images; no extra fingers or distorted hands
  visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere.
  Laptop screen (s1), airplane window (s2) and nameboard (s6) are all blank
  except the composited client name. Any faint marks are illegible at site size.
- [x] **PASS — Ritual neutral.** Festive lights, marigold and diyas only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 919555768604, displayPhone +91 95557 68604).
- [x] **PASS — Hero weight within target.** 607 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Transitions 2→3 (window → car), 3→4 (car → gate), 4→5 (gate → laptop) and 5→6 (laptop → balcony) read clean in stills — each portal frames the nested scene and no face is sliced. 1→2 is the weak spot: the laptop screen is smaller than the paste zone, so the nested scene spills above the laptop onto the window behind it. No regen was spent (faces are clear and the spill is the same class as accepted pilot defects). A live scroll probe is still required — the stills cannot prove the engine's feather + crossfade hides the edges in motion.

## Defects / notes

- comp1: the paste overhangs the top of the laptop screen by ~100px into the window/curtain area above it (screen is shorter than the 512px paste zone) — visible rectangle edge in stills; same class as pilot-accepted 'paste extends onto wall' defects. The engine crossfade should soften it in motion; live check still required.
- s1/s2 faces: fully clear of the paste zone; no face slices in any comp.

## Images

Generated 3 total, used 3. Wasted 0:
- None.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D98E32), story (S06 / north / festive_lights) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Home Is Where / Sukhdham Real Estate Takes You / Scroll to begin your story.);
  Next card = scene 2 (Descending Home / Sunrise over the city); loader-sub = THE NRI RETURNS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
