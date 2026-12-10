# QA report — Vadehra Real Estate · S11 First Salary, First Flat (Phase 3, worker C04)

Client: Vadehra Real Estate, Delhi, Delhi · phone +91 98100 86321 ·
story S11, cast north, style golden_hour_cinematic, headline H1, accent #C9A35C.
Built 2026-12-10. No push (coordinator pushes). Shared group S11-north-golden_hour_cinematic-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Find Your Dream Home / with Vadehra Real Estate", loader-name wordmark unchanged, loader-sub
  "FIRST SALARY, FIRST FLAT". Nameboard: NAMED — blank board hanging on the wall, top-left; inner rect 115,78,197,132; lines Vadehra|Real Estate at 32px Liberation Sans Bold, light text; verified at full size and at 390px (readable)..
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
- [x] **PASS — Ritual neutral.** Golden-hour housewarming with friends, samosas and chai; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 919810086321, displayPhone +91 98100 86321).
- [x] **PASS — Hero weight within target.** 500 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Transitions 2→3 (window → mirror), 3→4 (mirror → laptop) and 5→6 (front door → housewarming) read clean in stills — each portal frames the nested scene, no face sliced. 1→2 and 4→5 are the weak spots: both laptop portals are smaller than the paste zone, so the nested scene spills onto the wall/table around them. A live scroll probe is still required — the stills cannot prove the engine's feather + crossfade hides the edges in motion.

## Defects / notes

- comp1: the paste overhangs the laptop screen ~140px above it onto the wall (accepted class; same as sukhdham comp1).
- comp4: the laptop is small and low, so the paste overhangs onto the table and wall (accepted class).
- s1/s2: the protagonist's nose sits at the paste feather edge (~10px) — intact in the composites.

## Images

Generated 4 total, used 3. Wasted 1:
- s2 v1 (kept as s2-v1-superseded.webp): the man's nose crossed the paste zone ~40px; regenerated once, retry PASS (all faces just clear).

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #C9A35C), story (S11 / north / golden_hour_cinematic) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Vadehra Real Estate / Scroll to begin your story.);
  Next card = scene 2 (The Shared Room / Roommates and chaos); loader-sub = FIRST SALARY, FIRST FLAT.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
