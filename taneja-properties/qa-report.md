# QA report — Taneja Properties · S02 From Struggle to Dream (Phase 3, worker C04)

Client: Taneja Properties, Delhi, Delhi · phone +91 98714 08555 ·
story S02, cast north, style festive_lights, headline H1, accent #D98E32.
Built 2026-12-10. No push (coordinator pushes). Shared group S02-north-festive_lights-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Find Your Dream Home / with Taneja Properties", loader-name wordmark unchanged, loader-sub
  "FROM STRUGGLE TO DREAM". Nameboard: NAMED — blank wooden nameplate on the door, right side; inner rect 833,200,108,164; lines Taneja|Properties at 19px Liberation Sans Bold, light text; verified at full size and at 390px (readable)..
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
  SITE_CONFIG (wa/tel 919871408555, displayPhone +91 98714 08555).
- [x] **PASS — Hero weight within target.** 531 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Transitions 2→3 (phone → laptop), 3→4 (laptop → gate), 4→5 (gate → palm) and 5→6 (palm → door) read clean in stills — each portal frames the nested scene and no face is sliced. 1→2 is good: the window glass is larger than the paste zone, so the nested scene sits fully inside the window. Weakest is 2→3, where the phone is smaller than the paste zone. A live scroll probe is still required — the stills cannot prove the engine's feather + crossfade hides the edges in motion.

## Defects / notes

- comp2: the phone is smaller than the paste zone, so the nested scene overhangs the phone on both sides (accepted class; phone top sliver remains visible above the paste).
- comp5: the open-palm portal renders as a forearm/palm holding the nested scene from below — the shared group's own logged defect, accepted.
- comp1: the nested s2 teen's face sits close to the paste's left edge but is fully visible, not sliced.

## Images

Generated 4 total, used 3. Wasted 1:
- s2 v1 (media-generation-s2-0-13b9c818, kept as s2-v1-superseded.webp): teen read as an adult ~28 and his face entered the paste zone; regenerated once, retry PASS.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D98E32), story (S02 / north / festive_lights) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Taneja Properties / Scroll to begin your story.);
  Next card = scene 2 (First Result / A message that changed everything); loader-sub = FROM STRUGGLE TO DREAM.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
