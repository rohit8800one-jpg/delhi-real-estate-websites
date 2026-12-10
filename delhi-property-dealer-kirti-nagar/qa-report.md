# QA report — Delhi Property Dealer (Kirti Nagar, Delhi) — S02 · From Struggle to Dream

Pilot client for the story-dive rollout. Story S02, cast north, style fresh_monsoon, headline H5.
Client: Delhi Property Dealer, +91 99991 00280, mixed project type, Kirti Nagar, Delhi.

## QA gate (playbook §10) — honest results

- [x] Client name spelled exactly as `Delhi Property Dealer` in headline, loader, s6 scene line, footer and page title
- [ ] Real logo composited (or `NEEDS_LOGO` logged) — **FAIL / needs review**: the s6 nameplate and nameboard are blank (sample method — no compositing step in this task). A `logo.webp` exists in the site folder but is not referenced by index.html (pre-existing state, unchanged by this build); the topbar uses a text wordmark. Logo compositing onto the blank nameplate was not done.
- [~] Seam test — **PARTIAL**: static inspection of all 5 composited stills (comp1–comp6) shows no visible rectangle, jump or colour pop in the paste zone; each nested scene reads as sitting inside its portal (window → phone → laptop → gate → palm → door). A live scroll-through on desktop/mobile was NOT run in this session (no browser available to this agent) — the coordinator should probe it before sign-off.
- [ ] Same person recognisable across scenes; hands and faces clean — **PARTIAL / FAIL**: the same adult (short black hair, light stubble, checked shirt), teen, child and parents are recognisable across all 6 scenes. BUT in comp5 the father's and the teen's lower faces (mouth/chin) are covered by the nested s6 frame — they read as peeking over the picture, a visible cut at nose level. Same defect appears nested at small scale in comp4's centre. Each scene was already regenerated once (the allowed maximum), so this was not re-attempted. Needs a coordinator/user call: accept, or re-brief s5 with the two faces further from the portal.
- [x] No stray AI text anywhere in the images — nameplate/nameboard blank, laptop and phone screens blank, no logos or watermarks. Note: the papers in s5/comp5 carry illegible pseudo-text lines (not legible words); the savings jar in s3/comp3 holds a banknote that looks like a US dollar bill, not rupees — small inaccuracy, visible in the jar at bottom-left of comp3.
- [x] Ritual neutral — no religious iconography anywhere
- [x] No returns/appreciation claims anywhere (not applicable to S02; none present)
- [x] Footer disclaimer present — footer-note now reads "Demo listings — real properties replace them after the owner shares them. Visuals are representative." No RERA number anywhere (none provided).
- [x] Call and WhatsApp buttons use the right number — `tel:+919999100280` and `wa.me/919999100280` verified throughout index.html and SITE_CONFIG (not live-clicked — no browser in this session)
- [x] Hero asset weight 590 KB total images (s1 93 KB, s2 81 KB, s3 96 KB, s4 120 KB, s5 113 KB, s6 86 KB — all ≤150 KB); 6 × 1024px webp; story-ring.js 805,506 bytes
- [x] Reduced-motion and no-WebGL fallbacks kept from the shared engine — story-engine.js / story-style.css are byte-identical to the verified samples (md5 b0537fc84c30688b7e7bd6686c0207d5 / 730b6ff4e86f4f51ba7d83b4813c6cf6), not live-tested in this session

## Images

Generated 11 total, used 6 (the current s1–s6). Wasted 5: v1 s1–s5, superseded by the v2 regen — v1's faces straddled the central 50% paste zone (teen's face dead-centre in s2, adult's face inside the zone in s4, mother's face crossing the zone edge in s1, hands inside the zone in s5). v2 regenerated all five with an explicit "people entirely outside the central square" composition rule; s6 kept as-is (v1). The 5 PIL composites are pixel-diff 0 in the inner paste region (composite.py asserts passed).

Minor deviations accepted (not regenerated): s6 has two extra schoolboys in the background (not in the brief, wholesome, fully clothed); the adult's checked shirt changes colour across scenes (green in s3/s6, red in s4, blue in s5); s1's child sits bottom-left rather than centred under the bulb; s4's gate is a plain concrete arch, not a decorated project gate.

## Site build

- index.html backed up to `~/workspace/dive-story-rollout/pilot/delhi-property-dealer-kirti-nagar/index-backup.html`
- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` + `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`; `../site.js` and `../effects-newstyle.js` kept
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings untouched (6 listings, 6 photos, area Kirti Nagar); brand + story + 6 scenes + 3 chapters added
- Hero initial text = chapter 1 (H5); Next card = scene 2 "First Result"; loader "DELHI PROPERTY DEALER" / "FROM STRUGGLE TO DREAM"
- Section order now listings → insights → contact → about (about block moved byte-identical, verified)
- No demo ribbon, no "Demo Homes" text, no RERA, no prices anywhere in the site dir
- Shared files untouched: `~/workspace/gh-deploy/dive-story-samples/` and repo-root story-engine.js / story-style.css not modified
- NOT pushed (coordinator pushes)
