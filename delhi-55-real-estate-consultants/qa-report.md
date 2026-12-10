# QA report — Delhi 55 Real Estate Consultants (pilot, S07 Three Generations, One Roof)

- Slug: `delhi-55-real-estate-consultants` · City: Delhi · Phone: +91 93122 58130
- Story S07 · cast north · style fresh_monsoon (accent #4E7D7A) · headline H1
- Date: 2026-12-10 · Method: v2 mechanical backwards rebuild (see story.json)
- Images: generated 12 / used 6 / wasted 6
  - Wasted: s1, s2, s3, s4 first generations (faces leaned into the central 50% square, paste sliced them), s5 first generation (busy rainy-street window), s5 first retry (plain frosted window but grandchild still centred — headless child in composite).
  - Used: s1–s4 retries (strict keep-out wording), s5 second retry, s6 first generation.
  - Note: s5 was regenerated twice, not once — the first retry fixed the portal but not the people placement, and both earlier s5 versions produced a headless child in the composite. Flagged for the coordinator; no further regens were done.
- Hero weight: 770.2 KB total (s1 145,350 · s2 124,216 · s3 140,532 · s4 127,680 · s5 132,102 · s6 118,774 bytes; each 1024×1024, each ≤150 KB). story-ring.js 1,051,950 bytes, `node --check` OK.
- Composite asserts: inner paste max abs diff = 0 for all 5 composites (comp1–comp5).

## Playbook §10 QA gate

- [~] Client name spelled exactly as `client_display_name` in headline, loader, and on the nameboard — PARTIAL. Headline ("Find Your Dream Home / with Delhi 55 Real Estate Consultants") and loader ("DELHI 55 REAL ESTATE CONSULTANTS") are exact. The s6 nameboard is BLANK (no text composited, per the pilot method — same as the S05 sample). If the rollout requires a legible nameboard, that compositing step is still open.
- [~] Real logo composited (or `NEEDS_LOGO` logged); correct aspect ratio; legible at mobile size — NEEDS_LOGO. No logo path was supplied in clients.csv for this client; the site uses the text wordmark (DELHI 55 / REAL ESTATE CONSULTANTS), per the rollout rule of no logos for any client.
- [~] Seam test: scroll slowly through all 5 transitions on desktop and mobile, no visible rectangle, jump or colour pop — PASS on stills, NOT live-verified. All 6 composited webp were viewed: no seam rectangle crosses any face; portals are centred; nested scenes sit inside the portal frames (drawing / plan sheet / gate / doorway / window). A live scroll-through on desktop + a real phone was not possible from this session — needs a coordinator check before sign-off.
- [x] Same person recognisable across scenes; hands and faces clean — PASS. Same family (white-haired grandfather, saree grandmother, parents ~40, grandchild ~8 in yellow frock with two braids) recognisable in all 6 scenes. Minor: a few fingertips touch the paste corners in s1 (hands holding the drawing) and s4 (heirloom/moving boxes at the doorway edge); no face is cut.
- [x] No stray AI text anywhere in the images — PASS. Checked all 6 finals; s6 nameboard is blank; no letters, logos or watermarks.
- [x] Ritual/iconography matches `ritual` — PASS. Ritual neutral; no religious iconography anywhere; s4 door kept neutral.
- [x] No returns/appreciation claims anywhere — PASS (not applicable to S07; none present).
- [x] Footer disclaimer present; RERA shown only if provided — PASS. Footer contains "Visuals are representative." No RERA number was provided and none appears anywhere; no ₹ prices anywhere.
- [~] Call and WhatsApp buttons work with the right number — PASS in markup, NOT tap-tested. `tel:+919312258130` (7 links) and `wa.me/919312258130` (3 links) verified in index.html; no live tap test from this session.
- [x] Hero asset weight within target — PASS. 770.2 KB ≤ 1.2 MB; every scene ≤150 KB.
- [ ] Reduced-motion and no-WebGL fallbacks work — NOT VERIFIED. No live browser render was possible from this session; needs a coordinator check.

## Site edits verified (index.html vs backup)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` + `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`; `../site.js` and `../effects-newstyle.js` kept. All five references resolve to existing files.
- SITE_CONFIG parses; name/wa/tel/displayPhone/areas/photos/listings unchanged (6 listings, 6 photos, areas ["Karol Bagh"]); brand + story + 6 scenes + 3 chapters added.
- Hero initial text = chapter 1 (H1 lines, "Scroll to begin your story."); Next card = scene 2 "Plan Sheets / Everyone around the table"; loader-name exact client name; loader-sub "THREE GENERATIONS, ONE ROOF".
- Section order now listings < insights < contact < about (About block moved byte-identical — verified). Cosmetic nit: its HTML comment still reads "2 · ABOUT" though it is now last; left as-is per the byte-identical move instruction.
- No "Demo Homes" text, no demo ribbon, no RERA, no prices. Shared files untouched: `../story-engine.js` / `../story-style.css` md5-identical to the dive-story-samples originals; nothing under `~/workspace/gh-deploy/dive-story-samples/` was modified.
- Backup of the original index.html: `~/workspace/dive-story-rollout/pilot/delhi-55-real-estate-consultants/index-backup.html`. Raw generations + composites: `~/workspace/dive-story-rollout/pilot/delhi-55-real-estate-consultants/raw/`.

## Open items for the coordinator

1. Live scroll/seam check on desktop + real phone (checkbox 3), tap-test of call/WhatsApp (checkbox 9), reduced-motion / no-WebGL fallback check (checkbox 11).
2. Decide whether the s6 nameboard needs the client name composited (checkbox 1) and whether a logo is ever expected (checkbox 2, NEEDS_LOGO).
3. s5 second-regen flag noted above.
