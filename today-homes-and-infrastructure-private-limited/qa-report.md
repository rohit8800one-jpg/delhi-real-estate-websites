# QA report — Today Homes and Infrastructure Private Limited · S07 Three Generations, One Roof (Phase 3, worker C04)

Client: Today Homes and Infrastructure Private Limited, Delhi, Delhi · phone 011-41521888 ·
story S07, cast north, style festive_lights, headline H1, accent #D98E32.
Built 2026-12-10. No push (coordinator pushes). Shared group S07-north-festive_lights-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Find Your Dream Home / with Today Homes and Infrastructure Private Limited", loader-name wordmark unchanged, loader-sub
  "THREE GENERATIONS, ONE ROOF". Nameboard: NAMED — large framed board on the terrace wall, top-right; inner rect 665,268,242,178; lines Today Homes|and Infrastructure|Private Limited at 24px Liberation Sans Bold, light text; verified at full size and at 390px (readable)..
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
- [x] **PASS — Ritual neutral.** Festive lights, marigold, diyas and kites only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa null — landline, no WhatsApp; tel 01141521888, displayPhone 011-41521888).
- [x] **PASS — Hero weight within target.** 783 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Transitions 1→2 (drawing → plan sheet), 2→3 (plan sheet → garden gate), 3→4 (gate → heirloom door) and 5→6 (dining window → terrace) read clean in stills — each portal frames the nested scene. 4→5 is the weakest: the heirloom doorway in s4 is narrower than the paste zone, so the paste edge crosses the door posts (shared group’s logged defect class). No face is sliced in any transition. A live scroll probe is still required — the stills cannot prove the engine's feather + crossfade hides the edges in motion.

## Defects / notes

- s2 v1: mother’s chin sliver and boy’s jaw sliver at the paste edges, boy’s pointing hand inside the centre (covered by the paste; arm reads as going behind the nested scene). Retry was worse (mother’s face ~40% covered) so v1 kept.
- s1: grandmother’s cheek sits ~10px from the paste’s right edge — a sliver at most, accepted class.
- comp4: extra family members at the dinner table (shared group’s logged defect — reads as a large joint family, acceptable for S07).

## Images

Generated 4 total, used 3. Wasted 1:
- s2 retry (media-generation-s2-retry-0-2570e54a): mother’s face crossed the paste zone more than v1; v1 kept, retry wasted.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D98E32), story (S07 / north / festive_lights) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Today Homes and Infrastructure Private Limited / Scroll to begin your story.);
  Next card = scene 2 (Plan Sheets / Everyone around the table); loader-sub = THREE GENERATIONS, ONE ROOF.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
