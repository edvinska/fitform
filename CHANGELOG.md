# FITFORM 119.0 — Interface refinement

- Refined the introduction, training dashboard, navigation, controls and responsive layout with a coordinated appearance for each existing color theme.
- Profile setup now keeps the form open and restores the previous in-memory profile if saving fails. A retry is permitted after a transient storage error.
- Updated the scoped offline cache to 119.0.0. Existing records and static GitHub Pages deployment are preserved.
- Verified setup, a simulated storage failure and retry, the dashboard, exercise library, and 16 view/viewport combinations in headless Chrome with simulated local storage. JavaScript syntax, simulated service worker, and the photo/cache inventory checks also passed. Actual GitHub Pages, offline operation, and physical-device tests remain outstanding.

---
# FITFORM 118.0 — New introduction

- Added a first-visit introduction with links to profile setup and the exercise library. Existing profiles keep the training dashboard and existing data format.
- Updated the scoped offline cache version and GitHub Pages setup notes.
- Verified JavaScript syntax, simulated service-worker installation/routing, and the photo/cache inventory. Browser preview could not connect to the local server in this environment; the full browser suite, live GitHub Pages deployment, and physical-device/offline checks remain outstanding.

---

# FITFORM 117.0 — Final Studio handoff

## Completed
- All 290 exercise guides now have a visual reference (289 existing dedicated references plus one shared starting-position photo). ID 225, Forearm plank with knee taps, reuses ID 30 and explicitly identifies the image as the starting position, not the knee-tap action. No new action photo was accepted. An unrelated generated dashboard was discarded.
- All 296 v116 WebP assets and 289 previous catalog records are unchanged. The additional shared copy brings the package to 297 WebP files; both offline inventories contain 305 unique paths. Cache release 117.0.0, app title and device status updated. Training and storage logic unchanged.
- Catalog audit now checks declared shared-reference provenance and byte equality.

## Verification
- 12 checks passed: photo audit, simulated worker, smoke, coach, live62, recap63, focus64, rhythm65, atlas66, choice67, studio68 and guide88. JavaScript syntax checks also passed. Smoke includes 290 lesson renders, 216 plan configurations, 27 cardio configurations, 10 storage checks and 16 mobile views. Studio checks 190 expanded photo mappings. The actual HTTP/offline test was attempted and blocked by Chromium local-network policy (ERR_BLOCKED_BY_ADMINISTRATOR), not completed.
- This is a final packaged handoff, not production certification. Real iPhone installation, live deployment, offline persistence and professional review of exercise images and technique remain unverified. See RELEASE-CHECKLIST.md.

---

# FITFORM 116.0 — Studio Photo Expansion & Readiness Check

## Added
- ID 109 — Seated leg curl: static starting position with thigh restraint and rear lower-calf roller visible. In-app caption explains that the image shows the starting position only.
- ID 205 — Band-assisted pull-up: static mid-pull reference with loop attached to bar and supporting one foot. In-app caption reminds users to inspect and secure the band before use.
- Coverage: 289/290 exercise-specific photographic references (99.7% rounded); 1 written-only guide (ID 225, Forearm plank with knee taps). 296 WebP assets and 304 offline paths.

## Changed
- Updated photo catalog, both offline inventories, version labels and service-worker namespace to 116.0.0. Training and storage logic unchanged.
- Corrected the guide regression assertion for a singular search result ("1 exercise").
- Unsuitable leg-curl, knee-tap and unrelated composite outputs were not included. ID 225 remains written-only because generated poses show an excessive forward knee drive.

## Verification and release limitations
- Five executed suites passed: photo audit; simulated worker; smoke (290 lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks and 16 mobile checks); studio (189 expanded mappings, 12 appearance/mobile checks); guide filters (including singular result and simulated 100% coverage).
- All 294 previous WebP assets and 287 previous catalog records preserved. JavaScript syntax checked; ZIP integrity verified.
- Actual HTTP/offline test attempted but browser navigation was blocked by the environment (ERR_BLOCKED_BY_ADMINISTRATOR). Other test suites were not rerun. Live deployment, physical iPhone testing, actual offline operation and professional exercise technique validation remain outstanding. Not a production-readiness certification.

---

# FITFORM 115.0 — Studio Photo Expansion

## Added
- ID 288 — Tandem stance balance: individual AI-generated supported balance reference, fitted to 480 × 480 WebP with padding to preserve full-body framing. The feet are in a narrow staggered stance on a floor line; exact heel-to-toe contact is partly obscured by perspective. An in-app caption directs users to the written alignment instructions and nearby support. Not professionally validated.
- Coverage: 287 of 290 (99.0% rounded to one decimal, 98.966% unrounded); three written-only guides; 294 WebP files, 302 offline paths.

## Changed
- Updated photo catalog, both offline inventories, cache namespace to 115.0.0, browser title, device status and sidebar version label (previously still v113.0). Training and storage logic untouched.
- A second generation returned an unrelated dashboard and was discarded, including its unverified statistics. IDs 109, 205 and 225 remain written-only.

## Verification and limitations
- Five executed suites passed: photo audit (287 photo guides, 3 written-only, 294 decoded WebP assets, 302 unique offline paths); simulated worker; smoke (290 lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks); studio (187 expanded mappings, 12 appearance/mobile checks); guide filters (search, reset, four mobile widths, simulated full-coverage empty state, unchanged training state/plan).
- All 293 previous WebP assets and 286 previous catalog entries preserved; JavaScript syntax checked. ZIP integrity verified.
- Other suites not rerun. Actual iPhone testing, live deployment, live offline operation and professional technique validation remain outstanding.

---

# FITFORM 114.0 — Studio Photo Review & Release Readiness

## Changed
- No photographs added: the first contact sheet did not resolve the four remaining technical issues (leg-curl rear roller, pull-up band anchoring, shallow knee tap, tandem heel-to-toe alignment). Two further generations returned unrelated dashboard graphics; neither their images nor their statistics were used.
- Coverage remains 286 of 290 (98.6%); 4 written-only guides; 293 WebP assets and 301 offline paths.
- Guide filter regression now chooses a written-only example from the backlog, intersects search results with the catalog, and supports a zero-backlog release.
- Studio regression now derives expected photo mappings from the catalog; smoke and simulated worker tests derive cache counts from the inventories. Worker test also checks the exact cached URL set and release namespace against the app's inventory.
- Explore displays a specific empty-state message when all exercises have photos and the written-only filter is selected. This future state was verified using a temporary in-memory test; no actual photos were added.
- Browser title, status label and offline cache upgraded to 114.0.0. Training and storage logic unchanged.

## Verification and limitations
- Five executed suites passed: photo audit (286 photo guides, 4 written-only guides, 293 decoded WebP assets, 301 unique offline paths); simulated worker; smoke (290 lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks); studio (186 expanded mappings, 12 appearance/mobile checks); guide filters (including simulated complete coverage and unchanged training state/plan).
- All previous image assets, photo catalog, CSS and other unchanged files preserved. JavaScript syntax checked. ZIP integrity verified.
- Other suites were not rerun. Actual iPhone testing, live deployment, live offline operation and professional technique validation remain outstanding.

---

# FITFORM 113.0 — Studio Photo Expansion

## Added
- ID 177 — Prone band hamstring curl: static single-leg curled position with visible low rack anchor and band around ankle. Confirm anchor and attachment are secure; keep pelvis down.
- ID 255 — Leg press calf raise: static ankle position with forefeet at the lower portion of the footplate and heels free. Follow machine setup, set safety stops and confirm secure foot contact; the image does not validate equipment safety.
- Two AI-generated static exercise references, optimized to 480 × 480 WebP. Not professionally validated.

## Changed and preserved
- Coverage: 284 → 286 of 290 exercises (98.6%); four written-only guides remain. 293 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (301 paths), release labels, cache version 113.0.0 and test fixtures.
- All 291 previous WebP files byte-for-byte unchanged; all 284 prior catalog records value-for-value unchanged. Training and storage logic unchanged (app changes limited to release identifiers, photo map and offline inventory).

## Verification and limitations
- Photo quality gate passed: 286 photo guides, four written-only guides, 293 decoded WebP assets and 301 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks and simulated cache summary; no observed page errors. Browser title corrected after the browser tests.
- Studio regression passed: 186 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged training plan.
- Simulated service-worker installation, cleanup, routing and activation passed. JavaScript syntax checked.
- Two generated panels excluded: forearm plank knee bend and obscured tandem stance foot alignment. Other test suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional technique validation remain outstanding.

---

# FITFORM 112.0 — Studio Photo Expansion

## Added
- ID 158 — Pendulum squat machine: static bottom position with shoulder pads, pivoting lever and foot platform visible. Set safety stops and use a comfortable depth rather than copying the depicted depth.
- ID 259 — Standing band knee extension: static standing position with knee-height band and planted feet. Use secure anchoring and nearby balance support; the athlete is not holding the rack.
- Two AI-generated static references optimized as 480 × 480 WebP files; not professionally validated.

## Changed and preserved
- Coverage: 282 → 284 of 290 exercises (97.9%); six written-only guides remain. 291 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (299 paths), release labels, cache version 112.0.0 and test fixtures.
- All 289 previous WebP files and 282 previous catalog entries preserved byte-for-byte or value-for-value respectively. Training and storage logic unchanged.

## Verification and limitations
- Photo quality gate passed: 284 photo guides, six written-only guides, 291 decoded WebP assets and 299 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 184 expanded photo mappings, 12 appearance/mobile checks and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Two generated panels excluded: seated leg curl roller position and obscured tandem stance rear foot. Other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional technique validation remain outstanding.

---

# FITFORM 111.0 — Studio Photo Expansion

## Added
- ID 244 — Single-arm cable preacher curl: closer static view showing the supported upper arm, handle and low pulley. Lower legs are cropped. Follow written cues and verify technique independently.
- One AI-generated static reference, optimized as 480 × 480 WebP; not professionally validated.

## Changed and preserved
- Coverage: 281 → 282 of 290 exercises (97.2%); eight written-only. 289 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (297 paths), release labels, cache version 111.0.0 and test fixtures.
- All 288 previous WebP files and 281 previous catalog entries preserved. Training and storage logic unchanged.

## Verification and limitations
- Photo quality gate passed: 282 photo guides, eight written-only guides, 289 decoded WebP assets and 297 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 182 expanded photo mappings, 12 appearance/mobile checks and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- One generated dashboard was discarded; other panels not used due to unrelated exercises or unclear equipment/positioning. Only the single-arm cable preacher curl was integrated.
- Five executed suites passed; other suites not rerun. Browser title corrected after the test run. Physical iPhone testing, live deployment, live offline operation and professional technique validation remain outstanding.

---

# FITFORM 110.0 — Studio Photo Expansion

## Added
- ID 217 — Band high row: shoulder-height anchor and both handles visible at upper chest. Follow written cues to avoid leaning back and use a comfortable elbow position.
- ID 235 — Captain's chair knee raise: forearms supported on pads, knees raised and feet suspended.
- Two AI-generated static exercise references, cropped and optimized as 480 × 480 WebP; not professionally validated.

## Changed and preserved
- Coverage: 279 → 281 of 290 exercises (96.9%); 9 written-only. 288 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (296 paths), release labels and cache version 110.0.0.
- All 286 previous WebP files byte-for-byte unchanged; all 279 prior catalog entries and app.css unchanged. Training and storage logic unchanged.
- Updated release-specific test counts and simulated cache version fixtures.

## Verification and limitations
- Photo quality gate passed: 281 photo guides, 9 written-only guides, 288 decoded WebP assets and 296 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 181 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Seated leg curl panel excluded because roller was in front of the shins, not behind the ankles. Tandem stance panel excluded because exact heel-to-toe alignment was ambiguous.
- Five executed suites passed; other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 109.0 — Studio Photo Expansion

## Added
- ID 214 — Pendlay row: side-view hinged floor-reset setup with plates resting on the floor; grip partially obscured in this static view.
- ID 230 — Half-kneeling Pallof press: forward arm extension with chest-height lateral band. Follow written guidance to pad the knee and check the anchor.
- Two AI-generated static position references, optimized as 480 × 480 WebP; not professionally validated.

## Changed and preserved
- Coverage: 277 → 279 of 290 exercises (96.2%); 11 written-only. 286 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (294 paths), release labels and cache version 109.0.0.
- All 284 prior WebP files byte-for-byte unchanged; all 277 prior catalog entries and app.css unchanged. Training and storage logic unchanged.
- Updated release-specific test counts and simulated cache version fixtures. An initially stale worker test count was corrected and successfully retested.

## Verification and limitations
- Photo quality gate passed: 279 photo guides, 11 written-only guides, 286 decoded WebP assets and 294 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 179 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Band-assisted pull-up panel excluded because secure band attachment was unclear. Forearm plank panel excluded because it showed two knees resting rather than alternating taps.
- Five executed suites passed; other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 108.0 — Studio Photo Expansion

## Added
- ID 229 — Cable Pallof press: extended handle with lateral chest-height cable.
- ID 232 — Standing knee-to-elbow: raised knee crossing toward opposite elbow.
- ID 250 — Machine lateral raise: seated position with upper arms against the pads at shoulder height.
- Three AI-generated static position references, cropped and optimized as WebP; not professionally validated.

## Changed and preserved
- Coverage: 274 → 277 of 290 exercises (95.5%); 13 written-only. 284 WebP assets, including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (292 paths), release labels and cache version 108.0.0.
- All 281 prior WebP files byte-for-byte unchanged; 274 prior catalog entries and app.css unchanged. Training and storage logic unchanged.
- Updated release-specific test counts and simulated cache version fixtures.

## Verification and limitations
- Photo quality gate passed: 277 photo guides, 13 written-only guides, 284 decoded WebP assets and 292 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 177 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Tandem stance panel was excluded because exact heel-to-toe alignment was not confirmed. All other unphotographed exercises retain written guides.
- Five executed suites passed; other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 107.0 — Studio Photo Expansion

## Added
- ID 246 — Dumbbell skull crusher: oblique view of the lowered position with two visibly distinct dumbbells. Static AI-generated reference, not a full movement demonstration.

## Changed and preserved
- Coverage: 273 → 274 of 290 exercises (94.5%); 16 written-only. 281 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (289 paths), release labels and cache version 107.0.0.
- All 280 prior WebP files byte-for-byte unchanged; 273 prior catalog entries and app.css unchanged. Training and storage logic unchanged.
- Updated release-specific test counts and simulated cache version fixtures.

## Verification and limitations
- Photo quality gate passed: 274 photo guides, 16 written-only guides, 281 decoded WebP assets and 289 unique offline paths.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 174 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Three first-sheet panels were excluded: ID 217 low anchor rather than shoulder-height, ID 230 unclear band-to-hands connection, ID 288 unclear exact foot alignment. A second generation returned an unrelated dashboard and was discarded.
- Five executed suites passed; other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 106.0 — Studio Photo Expansion

## Added
- ID 157 — Belt squat machine: lowered squat position with visible waist belt and chain attached to the machine platform.
- ID 204 — Eccentric pull-up: top position on fixed bar with stable step beneath. Static reference only, not the lowering sequence.
- Two AI-generated static position references cropped and optimized as WebP. Two contact sheets were generated; six other panels were not used, including the band-assisted pull-up (unclear anchoring) and machine lateral raise (unclear pad contact).

## Changed and preserved
- Coverage: 271 → 273 of 290 exercises (94.1%); 17 written-only. 280 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (288 paths), release labels and cache version 106.0.0.
- All 278 prior WebP files byte-for-byte unchanged; 271 prior catalog entries and app.css unchanged. Training and storage logic unchanged.
- Updated release-specific test counts and simulated cache version fixtures.

## Verification and limitations
- Photo quality gate passed: catalog, backlog, runtime map, decoded images, inventory and release version.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 173 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Five executed suites passed; other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 105.0 — Studio Photo Expansion

## Added
- ID 286 — Bent-knee calf stretch: wall-supported staggered stance, both knees bent and heels grounded, man.
- One AI-generated static position reference cropped and optimized as WebP. IDs 232, 246 and 288 were rejected because cross-body alignment, separate dumbbell grips or exact tandem foot alignment were unclear. A second four-panel sheet returned unrelated exercises and was discarded.

## Changed and preserved
- Coverage: 270 → 271 of 290 exercises (93.4%); 19 written-only. 278 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (286 paths), release labels and cache version 105.0.0.
- All 277 prior WebP files byte-for-byte unchanged; 270 prior catalog entries and app.css unchanged. Training and storage logic unchanged.
- Guide filter test now uses tandem stance as the written-only example and checks the new calf stretch photo mapping.

## Verification and limitations
- Photo quality gate passed: catalog, backlog, runtime map, decoded images, inventory and release version.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 171 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Five executed suites passed; other suites not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 104.0 — Studio Photo Expansion

## Added
- ID 178 — Standing band hip extension: supported low-band hip extension, man.
- ID 287 — Wrist flexor stretch: palm-forward wrist-extension variation, woman. An explicit in-app caption distinguishes this from the written palm-up variation.
- ID 289 — Supported clock reach: supported lateral toe tap, woman.
- Three AI-generated static position references, optimized as WebP. Tandem stance excluded because exact heel-to-toe alignment was not clear.

## Changed and preserved
- Coverage: 267 → 270 of 290 exercises (93.1%); 20 written-only. 277 WebP assets including one home hero and six movement-position assets.
- Updated catalog, photo map, backlog, both offline inventories (285 paths), release labels and cache version 104.0.0.
- All 274 prior WebP files byte-for-byte unchanged; 267 prior catalog records and app.css unchanged. Training and storage logic unchanged.
- Updated guide-filter regression to use an exercise that remains written-only and to test the newly photographed wrist exercise and its explanatory caption.

## Verification and limitations
- Photo quality gate passed: catalog, backlog, runtime map, decoded images, inventory and release version.
- Guide filter regression passed, including search, reset, four mobile widths and unchanged training state/plan. Initial failure was a stale fixture expecting wrist flexor stretch to be written-only; corrected and reran successfully.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile checks, JS syntax and simulated cache summary; no observed page errors.
- Studio regression passed: 170 expanded photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preferences and unchanged plan.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Five executed suites passed. Other suites were not rerun. Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 103.0 — Studio Guide Access & Photo Quality Gate

## Added
- Direct All / Photo / Written guide filter buttons with library-wide counts in Explore. They preserve other active filters, synchronize with the advanced dropdown, and expose the selected state through aria-pressed.
- New `tests/photo_audit.py` release gate, included in GitHub Actions. Checks unique catalog and backlog IDs, exact file mappings, extra/missing WebP assets, runtime photo IDs, offline inventory equality, image decoding and cache version alignment.

## Changed and preserved
- Coverage unchanged: 267 of 290 exercises (92.1%); 23 written-only. Both image generation attempts produced unrelated exercises and were discarded.
- All 274 previous WebP assets and the entire photo catalog are byte-for-byte identical to v102. No training or storage logic changes.
- Release labels and cache version updated to 103.0.0; 282 unique offline paths.

## Verification and limitations
- Photo audit passed; it also rejected a temporary uncataloged image, which was removed before release.
- Guide filter regression passed, including quick buttons, dropdown synchronization, preserved search, reset, four mobile widths and unchanged training state/plan.
- Smoke suite passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 mobile view checks and simulated cache summary; no observed page errors.
- Studio regression passed: 167 expanded photo mappings, 12 appearance/mobile checks, three distinct accent colors and on-device preferences.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Physical iPhone testing, live deployment, live offline operation and professional exercise technique validation remain outstanding.

---

# FITFORM 102.0 — Studio Photo Expansion

## Added
- ID 176 — Hamstring walkout: extended-heel bridge position, woman.
- ID 220 — Prone swimmer reach: arms beside hips, man.
- Both are AI-generated static position references, cropped and optimized as WebP, not complete movement demonstrations.

## Changed and preserved
- Coverage: 265 → 267 of 290 exercises (92.1%); 23 remain written-only. 274 WebP assets including one home hero and six movement-position assets.
- Updated photo mapping, catalog, backlog, both offline inventories (282 paths; cache 102.0.0), release labels and test expectations.
- All 272 previous WebP assets, 265 prior catalog records and app.css verified unchanged. Training and storage logic unchanged.

## Verification and limitations
- Guide filter/catalog test passed: 267 photo guides, 23 written-only; search, reset, four mobile widths and unchanged training state/plan.
- Studio regression passed: 167 expanded photo mapping checks, 12 appearance/mobile checks and on-device preference. Corrected stale hardcoded mapping count in test output.
- Smoke suite passed: 282 cache paths, 274 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary; no observed page errors.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Pendlay row and forearm plank with knee taps excluded: torso too upright and knee drawn too far forward, respectively.
- Photos are AI-generated static references, not professionally validated technique demonstrations. Physical iPhone testing, live deployment and live offline operation not performed.

---

# FITFORM 101.0 — Studio Photo Expansion

## Added
- ID 201 — Assisted dip machine: AI-generated static reference depicting a woman at the supported top position, cropped and optimized as WebP.

## Changed and preserved
- Coverage: 264 → 265 of 290 exercises (91.4%); 25 remain written-only. 272 WebP assets including one home hero and six movement-position assets.
- Updated photo mapping, catalog, backlog, both offline inventories (280 paths; cache 101.0.0), release labels and test expectations.
- All 271 previous WebP assets, prior catalog records and app.css verified unchanged. Training and storage logic unchanged.

## Verification and limitations
- Guide filter/catalog test passed: 265 photo guides, 25 written-only; search, reset, four mobile widths and unchanged training state/plan.
- Studio regression passed: 165 expanded photo mappings, 12 appearance/mobile checks and on-device preference.
- Smoke suite passed: 280 cache paths, 272 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary; no observed page errors.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Seated leg curl, captain’s chair knee raise and leg press calf raise excluded due to ambiguous equipment contact. The second generation returned an unrelated dashboard and was discarded; its figures do not represent the release.
- Photos are AI-generated static references, not professionally validated technique demonstrations. Physical iPhone testing, live deployment and live offline operation not performed.

---

# FITFORM 100.0 — Studio Photo Expansion

## Added
Three AI-generated static exercise references, cropped from a four-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 191 | Smith machine bench press | man |
| 215 | T-bar row machine | woman |
| 258 | Single-leg knee extension machine | man |

## Changed and preserved
- Photo coverage: 261 → 264 of 290 exercises (91.0%); 26 remain written-only. 271 WebP assets including one home hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, version labels, both offline inventories (279 paths; cache 100.0.0), and regression test expectations.
- All 268 previous WebP assets, 261 prior catalog records and app.css verified unchanged. App JavaScript differs only in photo mapping, inventory and version labels; training and storage logic unchanged.

## Verification and limitations
- Guide filter/catalog test passed: 264 photo guides, 26 written-only guides; search, reset, four mobile widths and unchanged training state/plan.
- Studio regression passed: 164 expanded photo mappings, 12 appearance/mobile checks and on-device preference.
- Smoke suite passed: 279 cache paths, 271 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary; no observed page errors.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Dumbbell skull crusher (ID 246) excluded because the overlapping weights obscure the grip and positioning. All included photos are AI-generated static references, not professionally validated technique demonstrations. Physical iPhone testing, live deployment and live offline operation were not performed.

---

# FITFORM 99.0 — Studio Photo Expansion

## Added
Three AI-generated static exercise references, cropped from a four-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 210 | Chest-supported machine row | man |
| 242 | Preacher curl machine | man |
| 261 | Hip adduction machine | woman |

## Changed and preserved
- Photo coverage: 258 → 261 of 290 exercises (90.0%); 29 remain written-only. 268 WebP assets including one home hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, version labels, both offline inventories (276 paths; cache 99.0.0), and regression test expectations.
- All 265 previous WebP assets, 258 prior catalog records and app.css verified unchanged. Training and storage logic unchanged.
- Corrected an outdated scaption entry in the remaining-photo notes; the exercise was already photographed in v98.

## Verification and limitations
- Guide filter/catalog test passed: 261 photo guides, 29 written-only guides; search, reset, four mobile widths and unchanged training state/plan.
- Studio regression passed: 161 expanded photo mappings, 12 appearance/mobile checks and on-device preference.
- Smoke suite passed: 276 cache paths, 268 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary; no observed page errors.
- Simulated service-worker installation, cleanup, routing and activation passed after updating its expected inventory count.
- Machine lateral raise (ID 250) excluded due to ambiguous arm/pad contact. All included photos are AI-generated static references, not professionally validated technique demonstrations. Physical iPhone testing, live deployment and live offline operation were not performed.

---

# FITFORM 98.0 — Studio Photo Expansion

## Added
Three AI-generated static exercise references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 156 | Smith machine squat | man |
| 203 | Neutral-grip pull-up | woman |
| 252 | Dumbbell scaption raise | man |

## Changed and preserved
- Photo coverage: 255 → 258 of 290 exercises (89.0%); 32 remain written-only. 265 WebP assets including the home hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, version labels, test expectations and both offline inventories (273 paths; cache 98.0.0).
- All 262 previous WebP assets, 255 previous catalog records and app.css verified byte-for-byte unchanged (catalog records compared as JSON). App JavaScript differs only in photo mapping, offline inventory and release labels; training and storage logic unchanged.
- Batched synchronous lesson-render checks inside Chromium to avoid repeated browser round trips; all 290 lessons now pass, resolving the v97 incomplete smoke run. Corrected the appearance test's printed mapping count to 158 (the executed loop checked all 158 entries).

## Verification and limitations
- Guide filter/catalog test passed (258 photo and 32 written-only guides), including four mobile widths, search, reset and unchanged training state/plan.
- Studio regression passed, including 158 expanded mapping checks, 12 appearance/mobile checks and on-device preferences.
- Smoke suite passed: 273 cache paths, 265 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary; no observed page errors.
- Simulated service-worker installation, cleanup, routing and activation passed.
- Nine generated panels excluded: three due to unclear exercise form (IDs 176, 214, 288), and six from a second sheet that did not match the requested exercises. Static AI-generated references are not professionally validated; physical iPhone testing, live deployment and live offline operation were not performed.

---

# FITFORM 97.0 — Studio Photo Expansion

## Added
Four AI-generated static exercise references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 247 | Cable overhead triceps extension | woman |
| 249 | Cross-body cable triceps extension | man |
| 271 | Standing boxing footwork | woman |
| 272 | Heel dig cardio | man |

## Changed and preserved
- Photo coverage: 251 → 255 of 290 exercises (87.9%); 35 remain written-only. 262 WebP assets including hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, release labels and both offline inventories (270 paths; cache 97.0.0).
- All 258 previous WebP assets, prior catalog records and app.css verified unchanged. App JavaScript differs only in photo mappings, offline inventory and release labels; training and storage logic unchanged.

## Verification and limitations
- Guide filter/catalog, Studio appearance regression and simulated worker tests passed. All 262 WebP assets decoded; both offline inventories match, all paths exist, and JS syntax checks passed.
- Browser smoke checks passed for application initialization, 10 storage checks, 27 cardio configurations and 216 workout plan configurations. The complete lesson-render and remaining smoke checks exceeded the execution limit; no full-suite pass is claimed.
- IDs 229 and 259 excluded due to cable alignment and ambiguous knee attachment, respectively. Cardio photos show static positions rather than movement sequences. No professional technique validation, physical iPhone testing or live offline testing performed.

---

# FITFORM 96.0 — Studio Photo Expansion

## Added
Four AI-generated static exercise references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 162 | Dumbbell walking lunge | woman |
| 179 | Cable hip extension | man |
| 274 | Ankle alphabet | woman |
| 278 | 90/90 hip switches | man |

## Changed and preserved
- Photo coverage: 247 → 251 of 290 exercises (86.6%); 39 remain written-only. 258 WebP assets including hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, version labels, test expectations and both offline inventories (266 paths; cache 96.0.0).
- All 254 previous WebP assets, prior catalog entries and app.css verified unchanged. App JavaScript differs only in photo mappings, offline inventory and release labels; training and storage logic unchanged.

## Verification and limitations
- `tests/guide88.py`: 251 photo guides, 39 written-only; catalog/assets/backlog, filter, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/studio68.py`: 151 expanded mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 266 cache paths, 258 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary passed; no observed page errors.
- `tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed.
- IDs 217 and 220 excluded: far-side band grip was obscured and neck was excessively lifted, respectively. Walking lunge, ankle alphabet and 90/90 hip switches show static positions only, not the complete motions. Static AI-generated references are not professionally validated; live deployment, live offline operation and physical iPhone testing were not performed.

---

# FITFORM 95.0 — Studio Photo Expansion

## Added
Three AI-generated static exercise references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 161 | Walking lunge | man |
| 180 | 45-degree back extension | man |
| 279 | Open book stretch | woman |

## Changed and preserved
- Photo coverage: 244 → 247 of 290 exercises (85.2%); 43 remain written-only. 254 WebP assets including hero and six movement-position assets. The 85% milestone is reached.
- Updated photo mappings, catalog, backlog, version labels, test expectations and both offline inventories (262 paths; cache 95.0.0).
- All 251 previous WebP assets, prior catalog entries and app.css verified unchanged. App JavaScript differs only in photo mappings, offline inventory and release labels; training and storage logic unchanged.

## Verification and limitations
- `tests/guide88.py`: 247 photo guides, 43 written-only; catalog/assets/backlog, filter, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/studio68.py`: 147 expanded mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 262 cache paths, 254 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary passed; no observed page errors.
- `tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed.
- IDs 162, 235 and 246 excluded: both dumbbells were not clearly distinguishable in the lunge and skull crusher, and unobstructed suspension on forearm supports was not clear in the captain’s chair reference. The walking lunge is a single stride position and the open book stretch shows an intermediate position. Static AI-generated references are not professionally validated; live deployment, live offline operation and physical iPhone testing were not performed.

---

# FITFORM 94.0 — Studio Photo Expansion

## Added
Three AI-generated static exercise references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 228 | Standing Pallof press | man |
| 240 | Dumbbell Zottman curl | woman |
| 262 | Standing cable hip abduction | man |

## Changed and preserved
- Photo coverage: 241 → 244 of 290 exercises (84.1%); 46 remain written-only. 251 WebP assets including hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, version labels, test expectations and both offline inventories (259 paths; cache 94.0.0).
- All 248 previous WebP assets, prior catalog entries and app.css verified unchanged. App JavaScript differs only in photo mappings, offline inventory and release labels; training and storage logic unchanged.

## Verification and limitations
- `tests/guide88.py`: 244 photo guides, 46 written-only; catalog/assets/backlog, filter, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/studio68.py`: 144 expanded mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 259 cache paths, 251 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary passed; no observed page errors.
- `tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed.
- IDs 230, 286 and 287 excluded because the side anchor was not clear, rear knee bend was unclear and the wrist was flexed rather than extended, respectively. Zottman curl reference depicts only one position, not the full rotation sequence. Static AI-generated references are not professionally validated; live deployment, live offline operation and physical iPhone testing were not performed.

---

# FITFORM — cumulative changelog

# FITFORM 93.0 — Studio Photo Expansion

## Added
Four AI-generated static exercise references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 216 | Half-kneeling band pulldown | woman |
| 248 | Band triceps pushdown | man |
| 251 | Band lateral raise | woman |
| 253 | Cable front raise | man |

## Changed and preserved
- Photo coverage: 237 → 241 of 290 exercises (83.1%); 49 remain written-only. 248 WebP assets including hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, version labels, test expectations and both offline inventories (256 paths; cache 93.0.0).
- All 237 previously cataloged exercise photos, hero and six sequence assets, previous catalog entries and app.css preserved. App JavaScript differs only in the photo set, cache inventory and release labels; training and storage logic unchanged.
- The supplied named v92 archive contained four uncataloged exercise assets (240, 251, 286, 289); the new package includes only cataloged assets. ID 251 is now covered by the new v93 reference; the other three remain written-only.

## Verification and limitations
- `tests/guide88.py`: 241 photo guides, 49 written-only guides; catalog/assets/backlog, filter, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/studio68.py`: 141 expanded mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 256 cache paths, 248 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile checks and cache summary passed; no observed page errors.
- `tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed.
- IDs 178 and 289 excluded because the low-band anchor was not fully visible and toe contact/reach distance were ambiguous. Static AI-generated references are not professionally validated; live deployment, live offline operation and physical iPhone testing were not performed.

---

# FITFORM 92.0 — Studio Photo Expansion

## Added
Three AI-generated static exercise references cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 181 | Seated good morning | man |
| 197 | Band overhead press | woman |
| 256 | Bent-knee standing calf raise | man |

## Changed and preserved
- Photo coverage: 234 → 237 of 290 exercises (81.7%); 53 remain written-only. 244 WebP assets including hero and six movement-position assets.
- Updated photo mappings, catalog, backlog, release labels, test expectations and both offline inventories (252 paths; cache 92.0.0).
- All 241 previous WebP assets, app.css and 234 previous catalog entries preserved. Training and storage logic unchanged.

## Verification and limitations
- `tests/guide88.py`: catalog, assets, backlog, filter, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/studio68.py`: 137 expanded mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 252 cache paths, 244 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 lesson renders, 16 mobile checks and cache summary passed; no observed page errors.
- `tests/worker.cjs`: simulated installation, scoped cleanup, routing and activation passed.
- IDs 225, 232 and 288 excluded due to forward knee drive instead of a knee tap, unclear cross-body movement, and unclear tandem foot alignment. Initial staging contained extra files; rebuilt from a clean v91 archive and all listed checks passed. The static references are AI-generated and not professionally validated. Live deployment, real offline installation and physical iPhone testing were not performed.

---

# FITFORM 91.0 — Studio Photo Expansion

## Added
Four AI-generated static references, cropped from a six-panel contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 202 | Parallel-bar dip (top position) | man |
| 254 | Single-leg standing calf raise | man |
| 260 | Side-lying hip adduction | woman |
| 264 | Banded clamshell | man |

## Changed and preserved
- Photo coverage: 230 → 234 of 290 exercises (80.7%); 56 remain written-only. 241 total WebP files including hero and six movement-position assets.
- Updated photo mappings, catalog, remaining backlog, release labels, test expectations and both offline inventories (249 paths; cache 91.0.0).
- All 237 previous WebP assets, previous catalog entries and app.css verified byte-for-byte unchanged (catalog entries compared as JSON). App JavaScript changes restricted to photo IDs, cache inventory and version labels; training and storage logic unchanged.

## Verification and limitations
- `tests/guide88.py`: catalog, assets, backlog, filter, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/studio68.py`: 134 expanded mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 249 cache paths, 241 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 lesson renders, 16 mobile view checks and cache summary passed; no observed page errors.
- `tests/worker.cjs`: simulated installation, scoped cleanup, routing and activation passed.
- Standing knee-to-elbow (232) and open book stretch (279) excluded because the knee-to-elbow image showed same-side movement and the open book image obscured one arm. These static references are AI-generated and not professionally validated. Live hosting, real offline installation and physical iPhone testing were not performed.

---

# FITFORM 90.0 — Studio Photo Expansion

## Added
Four AI-generated static exercise reference photos (three men and one woman), cropped from a six-panel contact sheet and optimized as WebP, preserving aspect ratio at up to 480 px.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 184 | Staggered-hand push-up | man |
| 199 | Kettlebell strict press | woman |
| 219 | Prone I raise | man |
| 273 | Seated marching | man |

## Changed and preserved
- Photographic coverage: 226 → 230 of 290 exercises (79.3%); 60 remain written-only. 237 WebP assets including the existing hero and six movement-position references.
- Updated photo IDs, catalog, backlog, release labels, test expectations and both offline inventories (245 paths, cache version 90.0.0).
- All 233 previous WebP assets, previous catalog entries and app.css verified unchanged. App JavaScript changes restricted to photo IDs, cache inventory and version labels; training and storage logic unchanged.

## Verification and limitations
- `tests/guide88.py`: 230 photo guides, 60 written-only guides, catalog consistency, guide filters, search, reset, four mobile widths, unchanged state and plan passed.
- `tests/studio68.py`: 130 expanded photo mappings, 12 appearance/mobile checks, preferences and unchanged plan passed.
- `tests/smoke.py`: 245 cache paths, 237 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile checks and cache summary passed. No observed page errors.
- `tests/worker.cjs`: simulated cache installation, cleanup, routing and activation passed.
- IDs 246 (dumbbell skull crusher) and 286 (bent-knee calf stretch) excluded because the two weights and rear-knee flexion, respectively, were not clearly visible. Photos are AI-generated static references, not professionally validated demonstrations. Real offline operation, live GitHub Pages deployment and physical iPhone testing were not performed.

---

# FITFORM 89.0 — Studio Photo Expansion

## Added
Four AI-generated static exercise reference photos (two women and two men), cropped from a six-panel contact sheet and optimized as WebP, retaining aspect ratio at up to 480 px.

| ID | Exercise | Athlete presentation |
|---|---|---|
| 163 | Dumbbell stationary split squat | woman |
| 222 | Barbell shrug | man |
| 257 | Wall-supported tibialis raise | man |
| 263 | Side-lying clamshell | woman |

## Changed and preserved
- Photographic coverage: 222 → 226 of 290 exercises (77.9%); 64 remain written-only. Total 233 WebP assets, including the existing hero and six movement-position references.
- Updated photo IDs, catalog, backlog, release labels, test expectations and both offline inventories (241 paths, cache version 89.0.0). Guide filters reflect the new coverage automatically.
- All 229 previous WebP files, prior catalog entries and app.css verified unchanged. App JavaScript changes restricted to photo IDs, cache inventory and release labels; no intentional changes to training or storage logic.

## Verification and limitations
- `tests/guide88.py`: catalog partition and guide filters, search, reset, four mobile widths and unchanged training state/plan passed.
- `tests/smoke.py`: 241 cache paths, 233 decoded WebP assets, JS syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 lesson renders, 16 mobile view checks and device/cache summary passed.
- `tests/studio68.py`: 126 expanded photo mappings, 12 appearance/mobile checks, unchanged training plan and preference checks passed. No observed page errors in these browser tests.
- `tests/worker.cjs`: simulated cache installation, cleanup, routing and activation passed.
- IDs 252 (scaption) and 288 (tandem balance) excluded because arm angle and foot alignment/nearby support were ambiguous. Static AI images are illustrative, not professionally validated. Real offline operation, live GitHub Pages deployment, and physical iPhone testing were not performed in this release.

---

# FITFORM 88.0 — Studio Guide Discovery

## Added
- Explore → Refine results → Guide type: All guides (290), With photo (222), Written only (68). The choice combines with search, category, equipment, experience, target muscle, movement family, collections and sorting; Reset all restores the default.
- Exercise cards identify “Photo + guide” or “Written guide”. Explore now displays both photographed and written-only counts. These labels describe availability, not technique quality or suitability.
- Added `tests/guide88.py` and included it in the GitHub Actions quality workflow. It checks the complete catalog partition, on-disk photo IDs, guide modes, search, category intersection, filter count, collection navigation, reset, mobile widths, and unchanged stored state and plan.

## Changed and preserved
- Updated release identifiers and cache version to 88.0.0. Cache inventory remains 237 paths and 229 WebP assets.
- Chose a functional discovery improvement for this release rather than another photo batch. All existing assets, PHOTO-CATALOG.json, REMAINING-PHOTOS.md and PHOTO-README.md are byte-for-byte unchanged. No new photographs, backend, storage schema, or intentional training prescription changes.

## Verification
- `tests/guide88.py`, `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs` passed: 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, catalog/asset consistency, mobile layouts, appearance and simulated service-worker lifecycle.
- Existing `coach.py`, `live62.py`, `recap63.py`, `focus64.py`, `rhythm65.py`, `atlas66.py`, and `choice67.py` passed in injected Chromium.
- `tests/offline.py` was attempted but Chromium navigation to localhost was blocked by the environment (ERR_BLOCKED_BY_ADMINISTRATOR), before offline functionality could be exercised. Real offline operation, deployed GitHub Pages, physical iPhone and independent technique validation remain unverified. Existing CI includes real offline testing.

---

# FITFORM 87.0 — Studio Photo Collection

## Added
Five AI-generated static exercise references, two men and three women, cropped from a six-panel contact sheet with seams removed and optimized as WebP (up to 480 px, proportions retained).

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 135 | Heel taps | woman | `assets/photos/exercise-135.webp` |
| 151 | Pause bodyweight squat | man | `assets/photos/exercise-151.webp` |
| 164 | Rear-foot elevated split squat | woman | `assets/photos/exercise-164.webp` |
| 171 | Kettlebell Romanian deadlift | man | `assets/photos/exercise-171.webp` |
| 175 | Long-lever glute bridge | woman | `assets/photos/exercise-175.webp` |

## Changed
- Coverage: 217 → 222 of 290 entries (76.6%); 68 remain written-only. Total 229 WebP assets including home hero and six movement-position assets.
- Photo ID set, photo catalog, device-cache inventory, service worker (87.0.0, 237 cache paths), index title/footer, coverage documents and release-specific test expectations updated.

## Preserved
All 224 prior WebP files, prior catalog entries and app.css are unchanged. No intentional changes to exercise definitions, coaching, workout selection, timers, audio, appearance or storage.

## Verification
- `python tests/smoke.py`: 237 cache paths, 229 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 plan configurations, 290 exercise lesson renders, 16 mobile view checks and device/cache summary passed.
- `python tests/studio68.py`: 122 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed. No observed page errors.
- `node tests/worker.cjs`: simulated failed/successful installation, scoped cache cleanup, routing and activation passed. Previous asset bytes, catalog entries and remaining IDs verified.

## Limitations
ID 287 excluded because the wrist position depicts flexion rather than the intended flexor stretch. Static references cannot demonstrate movement timing; all AI-generated photos are illustrative and not professionally validated. Physical iPhone testing, real HTTP/offline operation and full interaction regression were not performed.

---

# FITFORM 86.0 — Studio Photo Collection

## Added
Five AI-generated static mobility references, three men and two women, cropped from a six-panel contact sheet with seams removed and optimized as WebP (up to 480 px, proportions retained).

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 281 | Wall shoulder slide | man | `assets/photos/exercise-281.webp` |
| 282 | Doorway chest stretch | woman | `assets/photos/exercise-282.webp` |
| 283 | Standing quadriceps stretch | man | `assets/photos/exercise-283.webp` |
| 284 | Supine hamstring stretch | woman | `assets/photos/exercise-284.webp` |
| 285 | Wall calf stretch | man | `assets/photos/exercise-285.webp` |

## Changed
- Coverage: 212 → 217 of 290 entries (74.8%); 73 remain written-only. Total 224 WebP assets including home hero and six motion-position images.
- `app.js`: photo ID set and device-cache inventory extended; release identifier 86.0. `service-worker.js`: cache version 86.0.0 and five new paths (232 total). `index.html`: title and footer updated.
- `PHOTO-CATALOG.json`: five new sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: updated counts, remaining IDs and excluded reference note.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: updated cache counts, photo-count expectations and cache version; no checks removed.
- `README.md` and `CHANGELOG.md`: release notes prepended; historical notes retained. An identical cumulative changelog is provided separately.

## Preserved
All 219 previous WebP assets, existing photo catalog records, raw exercise definitions and app.css verified unchanged. No intentional changes to coaching, workout selection, repetition logging, timers, audio, appearance, storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 232 cache paths, 224 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile view checks and device/cache-summary checks passed.
- `python tests/studio68.py`: 117 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed. No observed page errors in either injected Chromium suite.
- `node tests/worker.cjs`: simulated installation failure/success, scoped cache cleanup, routing and activation passed. Previous asset bytes, catalog records, raw exercise definitions and remaining IDs verified. ZIP integrity checked after packaging.

## Limitations
ID 287 excluded: generated wrist position shows flexion rather than the intended wrist flexor stretch. Wall shoulder slide is a setup-position reference. All photos are AI-generated static references, not independently professionally validated. Physical iPhone testing, audible playback, real HTTP/offline operation, CI execution and full workout interaction regression were not performed for this release.

---

# FITFORM 85.0 — Studio Photo Collection

## Added
Four AI-generated static mobility references, two men and two women, cropped from a six-panel contact sheet with dividers removed and portrait proportions retained (480 px high).

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 275 | Seated figure-four stretch | man | `assets/photos/exercise-275.webp` |
| 276 | Supine figure-four stretch | woman | `assets/photos/exercise-276.webp` |
| 277 | Adductor rock-back | man | `assets/photos/exercise-277.webp` |
| 280 | Thread-the-needle stretch | woman | `assets/photos/exercise-280.webp` |

## Changed
- Coverage: 208 → 212 of 290 entries (73.1%); 78 remain written-only. Total 219 WebP assets including home hero and six motion-position images.
- `app.js`: photo ID set and device-cache list extended; release identifier 85.0. `service-worker.js`: cache version 85.0.0 and four new paths (227 total). `index.html`: title and footer updated.
- `PHOTO-CATALOG.json`: four new sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: counts, remaining IDs and exclusions updated.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: release-specific cache, photo counts and version expectations updated; no checks removed.
- `README.md` and `CHANGELOG.md`: current release notes prepended; all existing release history retained. An identical cumulative changelog is provided separately.

## Preserved
All 215 previous WebP assets and app.css are byte-identical to v84. Existing photo catalog records and raw exercise definitions unchanged. No intentional changes to coaching, workout selection, repetition logging, timers, audio, appearance, storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 227 cache paths, 219 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile view checks and device/cache-summary checks passed.
- `python tests/studio68.py`: 112 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed. No observed page errors in either injected Chromium suite.
- `node tests/worker.cjs`: simulated installation failure/success, scoped cache cleanup, routing and activation passed. Previous image bytes, raw exercise definitions and remaining-photo IDs verified. ZIP integrity checked after packaging.

## Limitations
Excluded ID 278 (90/90 hip switches: unclear leg arrangement) and ID 279 (open book stretch: upper arm not opened). Static references illustrate recognizable positions rather than full movement sequences; the figure-four references show setup positions. Generated photographs are not independently professionally validated. Physical iPhone testing, audible playback, real HTTP/offline operation, CI execution and full workout interaction regression were not performed for this release.

---

# FITFORM 84.0 — Studio Photo Collection

## Added
Six AI-generated static exercise references (three women and three men) from a three-column, two-row contact sheet. Five gym references and one outdoor jogging reference. Panels cropped with seams removed and optimized as WebP, preserving their portrait proportions (480 px high).

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 265 | Recumbent bike | woman | `assets/photos/exercise-265.webp` |
| 266 | Treadmill flat walk | man | `assets/photos/exercise-266.webp` |
| 267 | Rowing ergometer | woman | `assets/photos/exercise-267.webp` |
| 268 | Stair climber | man | `assets/photos/exercise-268.webp` |
| 269 | Outdoor easy jog | woman | `assets/photos/exercise-269.webp` |
| 270 | Low-impact standing jacks | man | `assets/photos/exercise-270.webp` |

## Changed
- Coverage: 202 → 208 of 290 entries (71.7%); 82 remain written-only. 215 WebP assets include one home hero and six movement-position assets.
- `app.js`: photo22Ids and device cache inventory extended; release identifier 84.0. `service-worker.js`: cache version 84.0.0 and six new paths (223 total). `index.html`: title and footer updated.
- `PHOTO-CATALOG.json`: six new sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: coverage and remaining IDs updated.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: release-specific count and version expectations updated; no checks removed.
- `README.md` and `CHANGELOG.md`: release notes prepended and historical documentation retained. Identical cumulative changelog supplied separately.

## Preserved
All 209 previous WebP assets and app.css are byte-identical to v83. Existing catalog records and raw exercise definitions are unchanged. No intentional changes to coaching, workout selection, repetition logging, timers, audio, appearance, storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 223 cache paths, 215 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile view checks and device/cache-summary checks passed.
- `python tests/studio68.py`: 108 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed. No observed page errors in either injected Chromium suite.
- `node tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed. Previous asset bytes and remaining-photo IDs verified. ZIP integrity checked after packaging.

## Limitations
All six panels were retained as recognizable static references; they cannot demonstrate full motion, pace, or safe machine setup. Photos are AI-generated and not independently professionally validated. Physical iPhone testing, audible playback, real HTTP/offline operation, GitHub Actions execution and full workout interaction regression were not performed for this release.

---

# FITFORM 83.0 — Studio Photo Collection

## Added
Five exercise-specific AI-generated static photographic references (three men and two women), cropped from a three-column, two-row contact sheet and optimized as 480 × 480 WebP files.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 238 | Farmer carry | man | `assets/photos/exercise-238.webp` |
| 239 | Kettlebell farmer carry | woman | `assets/photos/exercise-239.webp` |
| 241 | Cross-body hammer curl | man | `assets/photos/exercise-241.webp` |
| 243 | Barbell reverse curl | woman | `assets/photos/exercise-243.webp` |
| 245 | Band biceps curl | man | `assets/photos/exercise-245.webp` |

## Changed
- Coverage: 197 → 202 of 290 entries (69.7%); 88 remain written-only. 209 WebP assets including home hero and six movement-position assets.
- `app.js`: photo22Ids and device cache inventory extended; release identifier 83.0. `service-worker.js`: cache version 83.0.0 and five new paths (217 total). `index.html`: title and footer updated.
- `PHOTO-CATALOG.json`: five new sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: coverage and remaining IDs updated.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: release-specific counts and version expectations updated without removing checks.
- `README.md` and `CHANGELOG.md`: release notes prepended; previous history retained. Identical cumulative changelog supplied separately.

## Preserved
All 204 prior WebP assets and app.css are byte-identical to v82. Existing photo catalog records and raw exercise definitions are unchanged. No intentional changes to coaching, workout selection, repetition logging, timers, audio, appearance, storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 217 cache paths, 209 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile view checks and device/cache-summary checks passed.
- `python tests/studio68.py`: 102 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed. No observed page errors in either injected Chromium suite.
- `node tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed. Previous asset bytes and ZIP integrity verified. Remaining-photo IDs checked against complete catalog.

## Limitations
Excluded the dumbbell skull crusher (ID 246) panel because two distinct dumbbells could not be clearly identified. It remains written-only. Reverse curl photo depicts the starting position, not a full movement. Photos are AI-generated static references, not independently professionally validated technique demonstrations. Physical iPhone testing, audible playback, real HTTP/offline operation, GitHub Actions execution and full workout interaction regression were not performed for this release.

---

# FITFORM 82.0 — Studio Photo Collection

## Added
Five exercise-specific AI-generated static photographic references (three men and two women), cropped from a three-column, two-row contact sheet, with dividers removed and optimized as WebP.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 231 | Seated knee tuck | man | `assets/photos/exercise-231.webp` |
| 233 | Bent-knee leg raise | woman | `assets/photos/exercise-233.webp` |
| 234 | Hanging knee raise | man | `assets/photos/exercise-234.webp` |
| 236 | Cable wood chop | man | `assets/photos/exercise-236.webp` |
| 237 | Suitcase carry | woman | `assets/photos/exercise-237.webp` |

## Changed
- Coverage: 192 → 197 of 290 entries (67.9%); 93 remain written-only. 204 WebP assets including home hero and six movement-position assets.
- `app.js`: photo22Ids and device cache inventory extended; release identifier 82.0. `service-worker.js`: cache version 82.0.0 and five new cache paths (212 total). `index.html`: title and footer updated.
- `PHOTO-CATALOG.json`: five sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: coverage and remaining IDs updated.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: release-specific count and version expectations updated, retaining existing checks.
- `README.md` and `CHANGELOG.md`: release notes prepended, preserving previous history. Identical cumulative changelog supplied alongside the ZIP.

## Preserved
All 199 prior WebP files and app.css verified byte-identical to v81. Existing photo catalog records and raw exercise definitions unchanged. No intentional changes to workout selection, coaching, repetition logging, audio, timers, appearance, storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 212 cache paths, 204 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile views and device/cache-summary checks passed.
- `python tests/studio68.py`: 97 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed.
- `node tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed. No observed page errors in the passing injected Chromium suites. Previous asset bytes and ZIP integrity verified.

## Limitations
Excluded the captain's chair knee raise (ID 235) panel because the image appears to show a seat beneath the athlete rather than an unsupported knee raise. It remains written-only. Photos are AI-generated static references, not professionally validated demonstrations. Physical iPhone testing, audible playback, real HTTP/offline operation, GitHub Actions execution and full workout interaction regression were not performed for this release.

---

# FITFORM 81.0 — Studio Photo Collection

## Added
Four exercise-specific AI-generated static photographic references (two men, two women), cropped from a three-column, two-row contact sheet with seams removed and optimized as WebP.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 223 | Hollow body tuck hold | man | `assets/photos/exercise-223.webp` |
| 224 | Plank shoulder tap | woman | `assets/photos/exercise-224.webp` |
| 226 | Side plank hip lift | woman | `assets/photos/exercise-226.webp` |
| 227 | Side plank reach-through | man | `assets/photos/exercise-227.webp` |

## Changed
- Coverage: 188 → 192 of 290 entries (66.2%); 98 remain written-only. 199 WebP assets including home hero and six movement-position assets.
- `app.js`: photo22Ids and device cache inventory extended; release identifier 81.0. `service-worker.js`: cache version 81.0.0, four new paths (207 total). `index.html`: title and footer updated.
- `PHOTO-CATALOG.json`: four sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: coverage and remaining IDs updated.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: release-specific count and version expectations updated; no test coverage removed.
- `README.md` and `CHANGELOG.md`: prepend release notes, preserving prior history. An identical cumulative changelog is supplied alongside the ZIP.

## Preserved
All 195 previous WebP files and app.css verified byte-identical to v80. Exercise definitions and IDs unchanged. No intentional changes to workout selection, coaching, repetition logging, audio, timers, appearance, storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 207 cache paths, 199 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile views and device/cache-summary checks passed.
- `python tests/studio68.py`: 92 added-photo mappings, 12 appearance/mobile checks, three distinct accent colors, on-device preference and unchanged training plan passed.
- `node tests/worker.cjs`: simulated failed/successful installation, scoped cleanup, routing and activation passed. No observed page errors in the passing injected Chromium suites. Archive integrity and previous asset bytes verified.

## Limitations
Excluded the forearm plank with knee taps (ID 225) and standing Pallof press (ID 228) panels because the knee position and band attachment respectively were unclear. These remain written-only. Photos are static AI-generated references, not professionally validated demonstrations. Physical iPhone testing, audible playback, real HTTP/offline operation, GitHub Actions execution and full workout interaction regression were not performed for this release.

---

# FITFORM 80.0 — Studio Photo Collection

## Added
Five exercise-specific AI-generated static photographic references (three men, two women), cropped from a three-column, two-row contact sheet with the seams removed and optimized as WebP.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 211 | Wide-grip seated cable row | man | `assets/photos/exercise-211.webp` |
| 212 | Single-arm dumbbell row from split stance | woman | `assets/photos/exercise-212.webp` |
| 213 | Kettlebell one-arm row | man | `assets/photos/exercise-213.webp` |
| 218 | Cable face pull | man | `assets/photos/exercise-218.webp` |
| 221 | Dumbbell shrug | woman | `assets/photos/exercise-221.webp` |

## Changed
- Coverage: 183 → 188 of 290 entries (64.8%); 102 remain written-only. 195 WebP assets including home hero and six movement-position assets.
- `app.js`: extend photo22Ids and device cache inventory; release identifier 80.0. `service-worker.js`: cache version 80.0.0 and five new paths (203 total). `index.html`: title and footer version updated.
- `PHOTO-CATALOG.json`: five sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: coverage and remaining IDs updated; rejected Pendlay row panel documented.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: release-specific cache counts, mapping counts and version assertions updated. A stale 183-photo assertion initially failed; corrected to 188 and rerun successfully. No test coverage removed.
- `README.md` and `CHANGELOG.md`: prepend this release; prior notes preserved. Separate identical cumulative changelog provided alongside ZIP.

## Preserved
All 190 previous WebP assets and app.css verified byte-identical to v79. All 290 raw exercise definitions and IDs unchanged. No intentional changes to coaching, workout selection, logging, timers, audio, appearance, local storage or training prescriptions. No backend or paid API added.

## Verification
- `python tests/smoke.py`: 203 cache paths, 195 decoded WebP assets, JavaScript syntax, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile views and device/cache-summary checks passed.
- `python tests/studio68.py`: 88 added-photo mappings, 12 appearance/mobile checks, three distinct accents, persisted preference and unchanged training plan passed after count assertion correction.
- `python tests/rhythm65.py`: 50 lesson/metadata checks, eight mobile layouts, simulated audio triggers and mute persistence passed.
- `python tests/atlas66.py`: 143 catalog checks, 13 coach selection/protection checks, four phone widths, coach navigation and specialist search passed.
- `node tests/worker.cjs`: simulated installation failure/success, scoped cleanup, routing and activation passed. No observed page errors in passing injected Chromium suites. Archive integrity and previous asset bytes verified.

## Limitations
Excluded the Pendlay row (ID 214) panel because it resembles a conventional bent-over row rather than the intended floor-reset variation. Images are static AI-generated references, not professionally validated technique demonstrations. Actual iPhone testing, audible playback, live HTTP/offline operation, GitHub Actions execution and full interaction regression were not performed for this release.

## Deployment
Privately back up personal training data, extract the complete ZIP into the existing GitHub Pages repository root including hidden files, and reopen online to update the cache. Never upload private backups publicly.

---

# FITFORM 79.0 — Studio Photo Collection

## Added
Four exercise-specific AI-generated static photographic references (two men, two women), cropped from a three-column, two-row contact sheet, preserving portrait framing and optimized as WebP.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 206 | Wide-grip lat pulldown | man | `assets/photos/exercise-206.webp` |
| 207 | Underhand lat pulldown | woman | `assets/photos/exercise-207.webp` |
| 208 | Single-arm lat pulldown | man | `assets/photos/exercise-208.webp` |
| 209 | Straight-arm cable pulldown | woman | `assets/photos/exercise-209.webp` |

## Changed
- Coverage: 179 → 183 of 290 entries (63.1%); 107 remain written-only. 190 WebP assets including the home hero and six movement-position assets.
- `app.js`: extend photo22Ids and device cache inventory; update release identifier. `service-worker.js`: version 79.0.0 and four additional paths (198 total). `index.html`: title and footer version updated.
- `PHOTO-CATALOG.json`: four sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: update coverage and remaining IDs; document rejected images.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: update release-specific assertions. `tests/rhythm65.py`: derive photo count from the catalog rather than stale hard-coded coverage. `tests/atlas66.py`: remove obsolete assumption that all IDs 150+ lack photos; retain metadata checks. `README.md` and `CHANGELOG.md`: prepend this release, preserve previous notes. Separate cumulative Markdown changelog included alongside ZIP.

## Preserved
All 186 previous WebP files verified byte-identical. All 290 raw exercise definitions and IDs and app.css unchanged. No intentional changes to training logic, coaching, manual workout selection, repetition tracking, training chimes, timers, three appearance themes, local storage or training duration. No backend or paid API added.

## Verification
- `python tests/smoke.py`: JS syntax, 198 cache paths, 190 decoded WebP assets, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile views and cache-summary checks passed.
- `python tests/studio68.py`: 83 added-photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preference and unchanged plan passed.
- `python tests/rhythm65.py`: 50 lesson/metadata checks, eight mobile layouts, sound events and mute persistence passed (simulated audio).
- `python tests/atlas66.py`: 143 catalog checks, 13 coach selection/protection checks, four mobile widths, coach navigation and specialist search passed.
- `node tests/worker.cjs`: simulated install failure/success, cache cleanup, routing and activation passed. No observed page errors in passing injected Chromium tests with simulated storage. Prior assets and ZIP integrity verified.

## Limitations
Excluded the neutral-grip pull-up (ID 203) and band-assisted pull-up (ID 205) panels because grip geometry and assistance-band placement are ambiguous. Retained images are static AI-generated references, not verified demonstrations of complete movement or technique. Real iPhone testing, audible playback, live offline operation, GitHub Actions execution, full interaction regression and independent professional fitness validation were not performed for this release.

## Deployment
Privately back up personal training data, extract the complete ZIP to the existing GitHub Pages repository root (including hidden files), and reopen online to update the cache. Never upload private backups publicly.

---

# FITFORM 78.0 — Studio Photo Collection

## Added
Five exercise-specific AI-generated static photographic references (two men and three women), cropped from a three-column, two-row sheet and optimized as WebP.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 145 | Seated calf raise machine | woman | `assets/photos/exercise-145.webp` |
| 195 | Dumbbell chest fly | man | `assets/photos/exercise-195.webp` |
| 196 | Band chest press | woman | `assets/photos/exercise-196.webp` |
| 198 | Seated dumbbell Z press | man | `assets/photos/exercise-198.webp` |
| 200 | Landmine shoulder press | woman | `assets/photos/exercise-200.webp` |

## Changed
- Photographic coverage: 174 → 179 of 290 entries (61.7%); 111 entries retain written guides. Total WebP assets: 186, including one home hero and six motion-position images.
- `app.js`: extended `photo22Ids` and device cache inventory, updated release number. `service-worker.js`: cache version 78.0.0 and five additional paths (194 total). `index.html`: updated title and footer version.
- `PHOTO-CATALOG.json`: five new sorted mappings. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: updated coverage and removed newly photographed IDs. Seated calf raise machine now has a reference.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: updated release-specific counts and assertions, including the newly covered ID 145. `README.md` and cumulative `CHANGELOG.md`: prepended this release; all earlier documentation retained. Separate cumulative changelog accompanies ZIP.

## Preserved
All 181 prior photographic asset bytes verified identical to version 77. All 290 raw exercise definitions and IDs and CSS unchanged. No changes to training logic, UI themes, local storage schema, virtual coach, manual workout builder, repetition tracking, sounds, timers or time preferences. No backend or paid API added.

## Verification
- `python tests/smoke.py`: Node syntax, 194 cache paths, 186 decoded WebP assets, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 exercise lesson renders, 16 mobile view checks and device panel/cache summary passed.
- `python tests/studio68.py`: 79 added-photo mappings, 12 appearance/mobile checks, three distinct accents, on-device preference and unchanged training plan passed.
- `node tests/worker.cjs`: simulated failed install, successful cache population, scoped cleanup, routing and activation passed.
- No observed page errors in injected Chromium with simulated local storage. Previous asset bytes and ZIP integrity verified.

## Limitations
Excluded the seated leg curl panel (ID 109) because the ankle roller placement is ambiguous. Five retained static poses visually match the catalog descriptions but do not demonstrate complete movements or establish correct technique. AI-generated images are not independently professionally validated. Real iPhone testing, audible playback, actual offline operation and full workout interaction regression were not performed for this release.

## Deployment
Privately back up training data, extract the complete ZIP into the existing GitHub Pages repository root (including hidden files) and reopen online to refresh the cache. Never upload private backups publicly.

---

# FITFORM 77.0 — Studio Photo Collection

## Added
Six exercise-specific AI-generated static photographs (three men and three women), cropped from a three-column, two-row contact sheet and optimized as WebP.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 187 | Single-arm dumbbell bench press | man | `assets/photos/exercise-187.webp` |
| 189 | Decline dumbbell bench press | woman | `assets/photos/exercise-189.webp` |
| 190 | Close-grip barbell bench press | man | `assets/photos/exercise-190.webp` |
| 192 | Standing cable chest press | woman | `assets/photos/exercise-192.webp` |
| 193 | Low-to-high cable fly | man | `assets/photos/exercise-193.webp` |
| 194 | High-to-low cable fly | woman | `assets/photos/exercise-194.webp` |

## Changed
- Photographic coverage: 168 → 174 of 290 entries (60%); 116 entries retain written guides. Total WebP assets: 181, including one home hero and six motion-position images.
- `app.js`: extended `photo22Ids` and release/device cache inventory. `service-worker.js`: cache version 77.0.0 and six new paths (189 total). `index.html`: release title and footer label updated.
- `PHOTO-CATALOG.json`: six new mappings, sorted by exercise ID. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: updated counts and remaining IDs.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: updated release-specific expectations. `README.md` and cumulative `CHANGELOG.md`: appended release information at the top; earlier release notes retained. A separate copy of the cumulative changelog accompanies the ZIP.

## Preserved
All previous photo bytes, 290 exercise definitions and IDs, storage schema, UI themes, virtual coach, manual workout builder, rep tracking, training sounds, break timers and 60–90-minute preferences. No backend or paid API added.

## Verification
- `python tests/smoke.py`: Node syntax, 189 cache paths, 181 decoded WebP assets, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 exercise lesson renders, 16 mobile view checks and device panel/cache summary passed.
- `python tests/studio68.py`: 74 added-photo mappings, 12 appearance/mobile checks, distinct accents, local theme preference and unchanged training plan passed.
- `node tests/worker.cjs`: simulated failed installation, successful cache population, scoped cleanup, routing and activation passed.
- No observed page errors in injected Chromium with simulated storage. Packaging verifies previous asset bytes and ZIP integrity.

## Limitations
All six panels were retained as static visual references based on visual matching; a single pose does not demonstrate the complete movement or establish safe technique. AI-generated equipment and posture are not independently professionally validated. Real iPhone testing, audible playback, actual offline operation and full workout interaction regression were not performed in this release.

## Deployment
Privately back up training data, extract the complete ZIP into the existing GitHub Pages repository root (including hidden files) and reopen online to refresh the cache. Never upload private backups publicly.

---

# FITFORM 76.0 — Studio Photo Collection

## Added
Five exercise-specific AI-generated static photographs (two men and three women), cropped from a six-panel contact sheet and optimized as WebP files.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 182 | Close-grip push-up | man | `assets/photos/exercise-182.webp` |
| 183 | Wide-grip push-up | woman | `assets/photos/exercise-183.webp` |
| 185 | Pike push-up | woman | `assets/photos/exercise-185.webp` |
| 186 | Dumbbell squeeze press | man | `assets/photos/exercise-186.webp` |
| 188 | Single-arm dumbbell floor press | woman | `assets/photos/exercise-188.webp` |

## Changed
- Photographic coverage: 163 → 168 of 290 entries (57.9%); 122 entries remain written-guide-only. Total WebP assets: 175, including the home hero and six motion-position images.
- `app.js`: extended `photo22Ids`, updated release/device cache inventory. `service-worker.js`: cache version 76.0.0, five new assets, 183 expected paths. `index.html`: updated release label and title.
- `PHOTO-CATALOG.json`: five new mappings, sorted by exercise ID. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: updated coverage and remaining IDs.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: updated release-specific expectations. All historical release documentation retained; cumulative `CHANGELOG.md` included in ZIP and copied separately.

## Preserved
Prior image assets byte-for-byte, all 290 exercise definitions and IDs, storage format, three selectable themes, virtual coach, manual workout selection, repetition tracking, training rings, rest countdowns and 60–90-minute preferences. No backend or paid API added.

## Excluded / limitations
The staggered-hand push-up (184) panel was excluded because the forward hand offset is more extreme than the written guide. Photos are illustrative static AI-generated references and are not independently professionally validated. Actual iPhone testing, audible playback, live HTTP/offline operation, and full workout interaction regression were not performed in this release.

## Verification
- `python tests/smoke.py`: Node syntax checks, 183 existing cache paths, 175 decoded WebP files, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile view checks and device panel/cache summary checks passed.
- `python tests/studio68.py`: 68 added-photo mappings, 12 appearance/mobile checks, distinct accents, persisted local theme preferences and unchanged plan/state on theme switch passed.
- `node tests/worker.cjs`: simulated cache installation failure/recovery, scoped cache cleanup, routing and activation passed.
- No observed page errors in the injected Chromium suites (simulated storage). ZIP integrity and earlier image bytes verified at packaging.

## Deployment
Privately back up training data, extract the full ZIP into the existing GitHub Pages repository root, including hidden files, and reopen online to refresh the cache. Never upload private backups publicly.

---

# FITFORM 75.0 — Studio Photo Collection

## Added
Five new exercise-specific AI-generated static photographic references, depicting three men and two women. Each has its own optimized WebP asset and catalog mapping.

| ID | Exercise | Athlete presentation | Asset |
|---|---|---|---|
| 168 | Barbell sumo deadlift | man | `assets/photos/exercise-168.webp` |
| 169 | Trap bar deadlift | woman | `assets/photos/exercise-169.webp` |
| 170 | Dumbbell staggered-stance Romanian deadlift | man | `assets/photos/exercise-170.webp` |
| 172 | Barbell hip thrust | man | `assets/photos/exercise-172.webp` |
| 173 | Dumbbell hip thrust | woman | `assets/photos/exercise-173.webp` |

## Changed
- Photographic coverage: 158 → 163 of 290 entries (56.2%); 127 remaining. Total WebP assets: 170 (including one hero and six movement-position images).
- `app.js`: extended photo ID allowlist, updated device diagnostics release number and cached-file inventory. `service-worker.js`: bumped cache version to 75.0.0 and added five assets (178 expected paths). `index.html`: updated title and displayed version.
- `PHOTO-CATALOG.json`: added five records. `PHOTO-README.md` and `REMAINING-PHOTOS.md`: refreshed counts and outstanding IDs.
- `tests/smoke.py`, `tests/studio68.py`, `tests/worker.cjs`: updated release-specific expectations.
- Added this cumulative `CHANGELOG.md`; earlier release notes are retained below and in README. Future releases should prepend their changes, exact asset IDs, verification and limitations to this file.

## Preserved
All prior photos byte-for-byte, 290 exercise definitions and IDs, storage format, neutral/purple/pink appearance choices, virtual coach, custom workout builder, rep tracking, training rings, rest countdowns and 60–90-minute preferences. No new external dependencies or paid API.

## Excluded / remaining
The generated kettlebell Romanian deadlift (171) shows two kettlebells, whereas the existing guide specifies one. It was excluded rather than assigned inaccurately. The 127 missing entries retain written guides. Photos are illustrative static AI-generated references, not independent professional technique validation.

## Verification
- `python tests/smoke.py`: JavaScript syntax, 178 cache paths, 170 decoded WebP assets, 10 storage checks, 27 cardio configurations, 216 workout configurations, 290 lesson renders, 16 mobile view checks, device panel/cache summary checks passed.
- `python tests/studio68.py`: 63 added-photo mappings, 12 appearance/mobile checks, distinct accent colors and unchanged training plan after theme switches passed.
- `node tests/worker.cjs`: simulated install failure and recovery, cache population and cleanup, routing and update activation passed.
- No observed page errors in the two injected Chromium suites. Tests used simulated storage and worker events. Real HTTP/offline operation, physical iPhone testing, audible playback, full workout interaction regression and independent professional validation were not performed in this release.
- ZIP integrity and prior-asset preservation verified during packaging.

## Deployment
Privately back up training records. Extract all files into the existing GitHub Pages repository root, including hidden files, and reopen online to update the cache. Do not publish personal backups.

---

## Historical release notes (retained from version 74 README)

# FITFORM 74.0 — Studio Photo Collection

Five new AI-generated static references: Box squat (150), Forward lunge (160), Lateral step-up (166), Controlled step-down (167), Frog pump (174). Three women and two men. 158 of 290 exercises have photographs; 132 retain written guides. The long-lever glute bridge panel was excluded because the heel placement was not sufficiently distinct. All previous photographs, exercise IDs, training logic, storage format and appearance options are unchanged.

Verification: 173 cache paths, 165 decoded WebP assets, JavaScript syntax, simulated worker installation/failure/routing, 290 lesson renders, 216 workout configurations, 27 cardio configurations, 10 storage checks, 16 general mobile views, 58 photo mappings above ID 99 and 12 appearance/mobile checks passed. No observed page errors in injected Chromium with simulated storage. Physical iPhone testing, actual offline operation, audible playback, full workout interaction regression and independent professional technique validation remain unverified.

Deploy: privately back up training data, extract the entire ZIP to the existing GitHub Pages repository root and reopen online to refresh the cache. Never publish personal backups.

---

# FITFORM 73.0 — Studio Photo Collection

Five additional exercise-specific AI-generated static references (IDs 152–155 and 159), depicting two men and three women. 153 of 290 entries now have exercise photographs; 137 retain written guides. The barbell box squat was excluded because the catalog entry requires no weights; a second mismatched contact sheet was not used. All existing exercise IDs, training logic, storage schema, three appearance options and prior photographic assets remain unchanged. New photographs are bundled locally and included in the cache inventory.

Verification: 168 cache paths, 160 decoded WebP assets, JavaScript syntax, simulated worker installation/failure/routing, 290 lesson renders, 216 workout configurations, 27 cardio configurations, 10 storage checks, 16 general mobile views, 53 photo mappings above ID 99 and 12 appearance/mobile checks passed. No observed page errors in injected Chromium with simulated storage. Actual iPhone testing, audible playback, real HTTP/offline operation, full workout interaction regression and independent professional technique validation remain outstanding.

Deploy: privately back up your training data, extract the entire ZIP into the existing GitHub Pages repository root and reopen online to update the cache. Never publish private backups.

---

# FITFORM 72.0 — Studio Photo Collection

Six new AI-generated photographic references (IDs 143, 144, 146–149), depicting three men and three women. 148 of 290 exercises now have static photographic references; 142 retain written guides. Existing exercise IDs, training logic, records and three appearance choices remain unchanged. New images are bundled locally and listed in the offline cache inventory.

Verification: Node syntax, 163 cache paths, 155 decoded WebP assets, simulated worker install/failure/routing, 290 lesson renders, 216 workout configurations, 27 cardio configurations, 10 storage checks, 16 mobile layouts, 48 photo mappings above ID 99 and 12 appearance/mobile checks passed. No observed page errors in injected Chromium with simulated storage. Actual iPhone, audio playback, real HTTP/offline operation and independent professional technique validation remain unverified. No full workout interaction regression was run for this photo-only release.

Deploy: privately back up training records, extract the complete ZIP to the existing GitHub Pages repository root and reopen online to refresh the cache. Never upload private backups publicly.

---

# FITFORM 71.0 — Studio Photo Collection

Seven additional AI-generated exercise-specific references (IDs 136–139, 141–142 and 165), depicting four women and three men. 142 of 290 entries have photographic references, 148 remain written guides. Six panels from the requested contact sheet and one matching panel from an otherwise mismatched second sheet were used. The other panels were excluded. All previous exercise IDs, 142 prior WebP files, workout logic, storage and three appearance options are unchanged. New photographs are bundled locally and added to the offline cache inventory.

Verification: Node syntax, 157 cache paths, 149 decoded WebP files, simulated service worker, 290 lesson renders, 216 workout configurations, 27 cardio configurations, 10 storage checks, 16 general mobile views, 42 photo mappings above ID 99, 12 appearance/mobile checks, manual exercise selection and actual repetition logging, eight builder layouts, simulated sound triggers and eight sound layouts passed. Browser tests used injected Chromium with simulated storage/audio. Physical iPhone testing, audible playback, live deployment, actual offline loading and independent professional technique validation remain unverified.

Deploy: privately back up training records, extract the full archive to the existing GitHub Pages repository root and reopen online to refresh the cache. Never upload private training backups to the public repository.

---

# FITFORM 70.0 — Studio Photo Collection

Five new exercise-specific photographs (IDs 126–129 and 140), using a mixed cast of three men and two women. 135 of 290 entries have photographs; 155 remain written guides. The calf-raise machine image and an unrelated labeled montage were excluded. The 137 previous WebP assets, exercise IDs, styling and training logic are unchanged. New image files are bundled locally and included in the 150-path offline cache inventory.

Verification: Node syntax, 150 cache paths, 142 decoded WebP assets, simulated service worker, 290 exercise lesson renders, 216 workout configurations, 27 cardio configurations, 10 storage checks, 16 general mobile views, 35 photo mappings above ID 99, 12 appearance/mobile checks, manual selection and repetition logging, and simulated training rings passed. An outdated photo-count expectation in the sound regression was updated and the suite passed on rerun. Browser tests used injected Chromium with simulated storage/audio. Actual iPhone testing, live deployment, audible playback, real offline operation and professional technique validation remain unverified.

Deploy by extracting the complete ZIP into the existing repository root. Back up training records privately and reopen online to refresh the cache.

---

# FITFORM 69.0 — Studio Photo Collection

Five new AI-generated exercise references (IDs 130–134) are bundled locally and included in the offline cache inventory. 130 of 290 catalog entries now have photos; 160 remain written guides. The new references depict three men and two women. A mismatched heel-taps image and unrelated promotional mockup were excluded. All previous exercise IDs, theme choices, workout and storage logic are unchanged.

Verification: Node syntax, 145 cache paths, 137 decoded WebP assets, simulated service worker, 290 exercise lessons, 216 plan configurations, 27 cardio configurations, 10 storage checks, 16 general layouts, 30 photo mappings for IDs above 99, 12 appearance layouts, manual workout selection and repetition logging, and simulated sound triggers passed. Browser tests used injected Chromium with simulated storage; actual iPhone audio, live deployment, real offline operation and independent professional validation remain unverified.

Deploy by extracting all files to the existing GitHub Pages repository root. Back up personal records privately first. Reopen online to update the cache.

---

# FITFORM 68.0 — Studio

## Release changes
- Neutral graphite is the default dark appearance. More → Appearance offers Neutral (graphite), Man (purple), and Woman (rose). These are optional visual styles only; anyone can use any palette. The preference is stored separately on this device and does not change training profile, coach selection, exercise eligibility or backup format. Photos are mixed across the catalog, independent of style.
- 25 additional AI-generated exercise references (IDs 100–108 and 110–125). 19 previously generated images and six new contact-sheet panels, including three men and three women in the latest sheet. 125 of 290 exercises now have individual photos; 165 remain written guides. The seated leg curl image was excluded because it appears to depict a leg extension. Do not rely on these images as professionally validated technique instruction. All 107 previously bundled assets retained byte-for-byte. No additional movement animations claimed.
- Catalog and coach recommendations now show compact exercise thumbnails in the manual workout builder. New photos appear in the exercise guide, training and rest preview whenever the corresponding exercise is selected. Missing images retain written-guide fallbacks. The complete 290-entry catalog, exercise IDs, repetition logging, 60/75/90-minute preferences and automatic rest/audio logic remain unchanged.
- Cache version 68.0.0 includes 140 file URLs. Updated offline diagnostics and worker regression. No server or paid API.

## Verification
- Injected Chromium with simulated local storage: 290 exercise lessons, 216 workout configurations, 27 cardio configurations, 10 storage checks, 16 general mobile layouts, 25 new photo mappings, 12 appearance layouts, palette preference and unchanged training plan checks passed. Manual workout builder, exact selection and actual-repetition history, recovery and exclusion safeguards, eight mobile layouts; simulated audio triggers and eight live-training layouts passed. Node syntax and service-worker event simulation passed. 132 WebP assets decoded, 140 cache paths checked. No observed page errors in passing suites. Screenshots are from sample profiles at 393 × 852 logical pixels. Real device, actual audible playback, deployed offline operation, CI execution and independent professional validation are not verified.

## Deployment
Privately export your training data before updating. Extract the complete ZIP into the existing repository root, including hidden files and assets. Keep the same GitHub Pages URL and open online to update. Never upload your personal backup to a public repository.

---

# FITFORM 67.0 — Violet Choice

## Release changes
- Today and Exercises now open a manual single-session workout builder. Search all 290 catalog entries by name, category, equipment or muscle terminology. Today's compatible exercises can be added individually; incompatible entries remain browsable but cannot be added. Coach picks appear alongside the catalog and can be added individually or together, up to 12 selected movements. Specialist movements require confirmation and are never automatically recommended.
- Edit sets, rep targets, rest intervals and timed-movement durations, reorder or remove movements and open their existing guides. Review the estimate including between-movement breaks and current available time. No silent exercise replacement or extra exercises: warm up separately or select an appropriate warm-up. The selected workout starts only after the daily check-in and existing storage, symptom, draft, recovery, experience and equipment checks. Recovery/entry-week limits can reduce sets or duration and are shown in the preview. The builder rejects over-budget sessions instead of dropping movements. A completed custom session credits the next plan slot; optional repeats require confirmation. Unstarted selections are held in memory, not persisted across reloads; active workouts are saved using the existing draft mechanism. Existing reusable routines remain in Training plan.
- Large actual-repetition quick buttons, numeric entry and plus/minus controls on resistance exercises; selecting a number does not itself log the set. Log set & rest commits the entered number, then retains automatic rest countdown, next-exercise cue and sound. The final set opens the existing explicit-feedback save flow. Manual sessions start each set with a blank actual-repetition field; prior load suggestions remain optional. Automatic sessions retain existing previous-set defaults. The planned repetition target and actual completed repetitions are separate.
- All 290 entries and 107 WebP assets preserved. Rule-based coaching only; no backend or paid API. 190 newer entries remain written guides, not photographic demonstrations. No results guarantee.

## Verification
- Injected Chromium, simulated local storage: manual selection, recommendation list, search, editing, reorder, exercise guide return, exact selected order, actual rep entry, automatic rest, completed history save, symptom guard, recovery limits, exclusions, time budget and eight mobile layouts passed. Regression: 216 workout configurations, 72 duration configurations, 27 cardio configurations, 290 lesson renders, 10 storage checks, 143 catalog checks, 13 Atlas coach checks, 19 Compass checks, 11 recap calculations, sound event logic and mobile layouts passed. No observed page errors in passing suites.
- Service-worker simulation, JavaScript syntax, ZIP integrity and 115 cache paths checked. Original asset bytes unchanged. Screenshots use sample records and locally embedded bundled photos in the injected harness. Physical iPhone testing, audible playback, real HTTP/offline operation, GitHub Actions execution and independent professional fitness validation remain unverified.

## Deployment
Back up personal data privately, extract the ZIP into the existing repository root and upload all files including hidden files. Keep the same GitHub Pages URL, reopen online to update the cache, and do not publicly upload personal backups. No server needed.

---

# FITFORM 66.0 — Violet Atlas

## Release changes
- 290 exercise entries, including 140 new written guides across eight movement categories. All new names are distinct from existing names; six legacy duplicate-name pairs remain to preserve saved IDs and history (284 distinct catalog names). Each addition includes equipment, difficulty, movement family, instructions, caution and common mistake. 75 new specialist entries are excluded from automatic plans and personal discovery matches; they are browsable and can be manually selected where the existing routine equipment rules permit. Confirm specific equipment and learn the setup before attempting these movements. This is an expandable catalog, not an exhaustive list of all possible exercises.
- New virtual coach shortcut on Today opens a compact explanation of the next eligible plan and individual rep/set targets. Check-in, symptoms, saved workout, storage, recovery and completed-week guards retain priority. The existing full coach and conversation remain accessible.
- Automatic exercise selection retains explicit equipment and muscle preferences, with goal-specific ranking and additional preference for movements with comfortable, positively logged work on earlier dates within 84 days. Uncomfortable/high-effort logs remove familiarity credit; this is not an injury assessment or proof of readiness. No automatic load increases. Future automatic plans can change as the catalog and history change; existing drafts, custom routines and completed records are not rewritten.
- Existing 100 photographic exercise guides and all 107 WebP files retained; additional entries have written guides and no movement-specific images. No backend or paid API. Audio cues, simplified navigation and 60/75/90-minute options retained.

## Verification
- Chromium injected HTML and simulated local storage: 290 lesson renders, 143 catalog assertions, 13 coach selection/protection checks, 216 workout configurations, 72 duration configurations, 27 cardio configurations, 10 storage checks, 19 Compass checks, 11 recap calculations. General layout checks, new coach at four phone widths, live coaching and sound/voice trigger regression checks passed. All previous 150 raw exercise records compared identical to version 65. No observed page errors in passing tests.
- 115 cache paths, 107 decoded WebP assets, syntax checks and service-worker simulation passed. Actual iPhone, audible sound, live HTTP/offline operation, CI execution and independent professional validation remain unverified. Coach is rule-based, not generative AI; no result guarantee. New instructions are editorial.

## Deployment
Privately back up training data, extract the full ZIP into the repository root, and upload all files (including `.nojekyll` and `.github`). Keep the same Pages URL for origin-scoped storage and reopen online to update. Do not downgrade after recording new exercise IDs. Never upload personal backups publicly.

---

# FITFORM 65.0 — Violet Rhythm

## Release changes
- Expanded the exercise catalog from 100 to 150, retaining original exercise IDs and 107 existing photographic assets. The 50 new movements include written setup, movement instructions, safety cautions, common mistakes, technique corrections, movement families and qualitative muscle classifications. New movements have explicitly labelled written-guide tiles, not recycled or fabricated exercise photos. Movement-specific photos and animations for the additions are not included. All 150 can be searched, filtered and used by eligible plans and routines.
- Larger exercise-card titles, more readable equipment text, clearer upcoming movement labels and compact sound controls maintain the simplified Today / Exercises / Progress / More interface. 60/75/90-minute time choices and adaptive workload limits are retained.
- Default-on training chimes, generated locally with Web Audio: two descending notes at rest start, three rising notes when training starts or rest ends, two repeated notes at timed-exercise expiry, and a four-note finish signal. Sound toggle and test ring are accessible from Today and the live session controls. Voice remains independently optional. The sound preference is stored separately on the device, not in the training backup.
- Keep the app open and device sound audible. iOS browser audio requires user interaction (the app attempts to unlock audio on taps); sound may not play when the device is muted, locked, backgrounded, audio is interrupted, or the browser does not support Web Audio. No background alarm or notification is promised. Visual countdowns remain available. Test ring lets users check their device audio before exercising.
- No backend, paid API, or new audio asset downloads. Storage schema and original IDs are preserved; do not downgrade to a release that lacks the new IDs after logging new exercises.

## Verification
- Injected Chromium with simulated storage: 150 lesson renders, 50 additional written-guide and metadata checks, 216 plan configurations, 72 duration/unique movement configurations, 27 cardio configurations, 10 storage checks, 16 general mobile layouts, 12 guided-flow layouts, eight new rhythm layouts, 19 coach checks, eight coach layouts, eight live coaching layouts and 11 recap calculations. Chime tests use a simulated audio device and verify note schedules on actual workout buttons, manual and automatic rest end, timed completion, finish and the saved mute preference. No observed page errors in passing suites.
- 115 expected cache paths and 107 WebP assets checked, simulated worker installation/failure/routing passed. Real HTTP/offline loading, actual iPhone audio, native device testing and independent professional fitness validation remain unverified. New exercise guides are editorial.

## Deployment
Back up your training data privately. Extract the complete ZIP to the repository root and upload all files (including `.nojekyll` and `.github`). Keep the same Pages URL for local records. Reopen online to update the service worker. Do not upload personal training backups to a public repository.

---

# FITFORM 64.0 — Violet Focus

A simplified, larger-type mobile experience for iPhone-sized screens. No backend or paid API is required.

## What changed
- Four primary navigation destinations: Today, Exercises, Progress, More. Training plan, coach, settings, search, all studios and the original dashboard are available under More.
- Today has a prominent Start training (or Resume training) button. The 60/75/90-minute choices update the saved time preference without changing an unfinished workout. Existing shorter preferences remain valid; new profiles default to a 75-minute available-time budget. Check-in and completed-week protections still apply.
- The live workout emphasizes exercise name, photo, set counter, target repetitions, actual logged repetitions and elapsed time. Optional effort rating, technique, history and secondary controls remain accessible.
- Working-set rests and between-exercise breaks start automatically after logging. The rest screen previews the next exercise/set, its rep/time target and the most recent recorded result; pause, adjust or continue now. Expiration prepares the next exercise but does not automatically log or start a working set. Optional browser voice cues announce the next movement and set at workout start, rest start and rest end. Voice output requires browser/device support; it may be unavailable when the phone is locked or the app is backgrounded.
- Longer strength sessions for intermediate/advanced profiles use more warm-up time, longer rests and an eligible comfortable aerobic segment, without automatically increasing working-set counts. Lower readiness, entry/recovery weeks, high recent effort, equipment limitations and shorter check-ins may result in shorter sessions. Duration is an estimate/ceiling, not a quota. Actual time varies.
- Existing local records, backup format, photos and safety checks are preserved. No migration is needed.

## Verification
Chromium with injected HTML and simulated local storage: 216 workout configurations, 72 additional duration/unique-movement configurations, 27 cardio configurations, 100 lessons, 10 storage checks, 16 general mobile view checks, 12 new guided-flow layout checks (320, 360, 393, 430 px), 19 coaching checks, live coaching/overview and 11 recap calculations. The new tests exercise actual Start training and Complete set controls, auto rest, next-exercise labels, captured speech text, saved rest deadlines, countdown expiration and final exercise completion. Service-worker event simulation passed; all 115 cache entries and 107 WebP assets were verified. Example intermediate gym plan with available time 60/75/90 minutes estimated 58/75/84 minutes. Screenshots use sample training data. Voice audio on an actual iPhone, live HTTP/offline operation and GitHub Actions execution have not been verified here. No independent professional validation of training guidance or imagery is implied.

## Deployment
Back up data privately first. Extract this ZIP into the repository root and upload all files, including `.nojekyll`. Keep the existing GitHub Pages URL to retain origin-scoped local records. Do not upload personal backups to the public repository. Reopen FITFORM online to allow its service worker to update. Use the installation panel under More → Profile, preferences and data for offline checks.

---

# FITFORM 63.0 — Violet Reflect

## Release changes
- Expandable movement-by-movement recap in workout completion and historical session review. Counts positive recorded repetitions and timed movements, and reports preparation sets separately. The recap is computed from existing records without writing additional data.
- For loaded exercises, compare best repetitions at the last positive weight recorded in the session with the best repetitions at that exact weight on the latest matching earlier date. Same-day and future records and preparation sets are excluded. No automatic load changes or performance claims; technique and equipment may differ.
- Existing explicit effort/feedback selection, atomic workout saving and storage schema retained. All 107 WebP assets and black-and-purple design preserved. Cache version 63.0.0.
- New `tests/recap63.py` integrated into GitHub Actions. Fixed a stale page-title assertion in the real offline test; it now reads the title from index.html.

## Verification
- 11 targeted recap calculation checks, four phone widths, read-only expansion, explicit feedback, save and historical recap: passed in injected Chromium with simulated storage.
- Smoke suite: 216 workout configurations, 27 cardio configurations, 100 exercise lesson renders, 16 mobile view checks, 10 storage checks. Compass: 19 targeted checks and eight mobile layouts. Live 62: eight layout checks across four widths and read-only overview, technique and symptom checks. No observed page errors in passing suites.
- 107 WebP assets decode and all 115 cache paths exist. JavaScript syntax and simulated service-worker checks passed. Real HTTP test attempted but blocked by administrator policy; actual offline operation, live GitHub deployment, GitHub Actions execution, physical-device testing, full interaction regression and independent exercise validation remain outstanding.
- Back up training records privately before replacing all repository files. The ZIP contains application files at its root, including `.github` workflow and tests. Never upload private data backups to a public repository.

---

# FITFORM 62.0 — Violet Precision

## Release changes
- A compact live exercise-specific technique cue appears below the set controls, using the existing exercise field guide. Expand to see the common mistake, equipment preparation and full movement lesson. Hidden during rest, symptom stop or a storage warning. This is a reminder, not form detection or professional assessment.
- Session overview replaces the primary workout-list shortcut. Shows recorded working sets and timed movements, with current, upcoming, logged, partially logged and not logged states. Preparation sets excluded. Snapshot is read-only, not a target to complete at all costs. No automatic changes to load, timers or prescriptions.
- Existing storage schema, 107 photographic assets, black-and-purple theme and GitHub Pages architecture retained. Cache 62.0.0. New live regression test added to GitHub Actions.

## Verification
- Chromium injected HTML with simulated storage: live technique and overview controls at four mobile widths (eight layout checks), logged/partial/unlogged state calculations, rest and symptom behavior, unchanged session and storage when viewing overview, no observed page errors.
- Existing smoke suite: 216 plan configurations, 27 cardio configurations, 100 lesson renders, 16 mobile view checks, 10 storage checks; 19 Compass checks and eight mobile coach layouts. All 115 cache paths and 107 WebP files verified. Node syntax and simulated service-worker tests passed.
- Actual offline installation, GitHub Actions execution, live deployment, physical-device testing, full regression testing and professional fitness validation remain unverified. Coach remains rule-based and photographs are AI-generated references. Back up your data privately before replacing all repository files. See deployment steps below.

---

# FITFORM 61.0 — Violet Compass

## Release changes
- Today’s coaching brief prioritizes concerning symptoms, data-storage problems, saved sessions, a missing check-in, recovery, planned weekly completion and the actual scheduled day. It is a read-only recommendation; the user must review and start a session through the existing controls.
- Guided coaching now recognizes a unique matching exercise name from the catalog, offers it for confirmation, and retains the exercise selection across relevant follow-up choices. Ambiguous questions remain unselected. The latest response is recomputed on reopening, and a changed action requires review before proceeding.
- Added a twelfth guided topic, “What should I do today?”, and a dedicated coach card. Conversations remain transient and rule-based; no external AI, medical clearance or automatic load changes.
- All 107 WebP assets, existing storage schema, exercise identifiers, black-and-purple theme and GitHub Pages architecture retained. Cache version 61.0.0.

## Verification
- Added `tests/coach.py` to GitHub Actions. Local Chromium injection with simulated storage passed 19 targeted Compass checks, eight mobile coaching layout checks, catalog confirmation, follow-up context, privacy and refreshed safety-action checks. No observed page errors in those tests.
- Existing smoke suite passed 216 plan configurations, 27 cardio configurations, 100 lesson renders, 16 mobile view checks and 10 storage checks. All 115 cache paths and 107 WebP assets verified; Node syntax and simulated worker suite passed.
- Actual HTTP/offline test, live deployment, physical-device behavior, full interaction regression and professional fitness validation are not established by these simulated tests. See deployment instructions in the previous release below.

---

# FITFORM 60.0 — Violet Infinity

## Release changes
- Added a device setup panel in Profile, with home-screen installation guidance, launch-mode information and an on-demand read-only inventory of the 115 release cache URLs. This checks the current release's scoped cache; it does not certify offline operation, browser persistence or native-app installation.
- Retained the v59 restore concurrency checks and service-worker install failure reporting, all existing fitness functionality, storage schema, 107 WebP assets and dark black-and-purple theme. Cache version 60.0.0.
- Added GitHub Actions quality workflow and a real-browser offline test, in addition to the existing simulated storage and worker suites. GitHub Actions execution is not verified in this environment.

## Verified in this release
- Node syntax and service-worker simulation passed; 115 cache paths present, 107 WebP images decoded.
- Chromium injected HTML with simulated storage: 10 storage checks, 216 plan configurations, 27 cardio configurations, 100 exercise lessons, 16 mobile view checks, device panel and cache-summary checks. No observed page errors in that suite.
- Real local HTTP navigation was blocked by the environment; real storage, cache inventory against actual browser caches, offline reload, live deployment, physical devices and full interaction regression remain unverified. The actual offline test is included for a normal browser environment, not claimed as passed.
- Coaching uses rules, not generative AI; exercise imagery is AI-generated and not independently professionally validated.

## Deploy on GitHub Pages
1. Export a private backup from the existing app. Never upload it to a public repository.
2. Extract the entire release at the repository root, preserving `.nojekyll`, `assets/`, and `.github/` if you want automated tests. Replace the existing application files.
3. In repository Settings → Pages, publish from the chosen branch and root folder. Open the site online, then use Profile → Make it yours → Check offline files. Test an offline reload before depending on offline training.
4. Review the Actions tab for quality-check results. The application itself has no build dependencies. Tests require Node, Python, Pillow, Playwright and Chromium; the workflow installs these automatically. GitHub Actions availability and usage limits depend on the repository/account.

---

# FITFORM 59.0 — Violet Assurance

## Production reliability improvements
- Restore confirmation now checks that the stored record has not changed since the backup file was selected. Clear-data confirmation also checks the captured record before replacement. Normal writes retain existing stale-tab protection. This is a best-effort check, not a cross-tab transaction or lock.
- Backup size validation uses UTF-8 byte size consistently for local loading, saving and importing. The 8 MiB application limit is not a guarantee of browser storage capacity.
- Initial and subsequent service-worker install failures now report a useful status instead of silently waiting. Already-downloaded updates can be installed without first requiring another update download. Explicit service-worker activation extends the message event lifetime.
- Existing storage schema, training features, exercise IDs, black-and-purple theme and all 107 photographic assets retained. Cache version 59.0.0.

## Verification
- Node syntax checks; 115 cache paths exist; 107 WebP assets decode.
- Chromium injected HTML, CSS and JS with simulated localStorage: 10 storage checks, 216 plan eligibility/duplicate checks, 27 cardio duration configurations, all 100 exercise lesson renders and 16 mobile view checks. No observed page errors in these tests.
- Node service-worker event simulation: failed install preserves old cache, successful install populates 115 entries, scoped cache cleanup, navigation and asset routing, ignored non-GET/out-of-scope requests, explicit activation.
- Repeatable tests included: `python tests/smoke.py` (Python Playwright and Pillow, Chromium and Node required) and `node tests/worker.cjs`. No dependencies are needed to host the actual application.
- Local HTTP and routed HTTPS navigation were blocked by the browser environment. Real browser storage, actual service-worker installation and offline operation, physical-device testing, full interaction regression and live deployment remain unverified. The local instructor is rule-based and exercise photos are AI-generated, not professionally validated.

## Deployment
Export personal data privately before replacing files. Extract the entire ZIP into the existing GitHub Pages repository root and retain `.nojekyll` and `assets/`. Never upload personal backups to a public repository. The `tests/` folder contains development checks only and can be omitted from the deployed site.

---

# FITFORM 58.0 — Violet Interaction

## Release notes
- Persistent modal heading and close control with responsive sticky exercise tabs. The existing shared status announcement moves into the active native dialog, so save and validation feedback is not obscured behind the dialog's top layer. The original toast returns to the main page on close.
- Direct navigation restores browsing position in Explore and Progress. Programmatic shortcuts retain their intentional scroll behavior.
- Improved mobile navigation typography, touch feedback, tap targets and reduced-motion support. Background scrolling is locked while a modal is open.
- No changes to training prescriptions, stored-record schema, exercise IDs or the 107 photographic WebP assets. Offline cache version 58.0.0.

## Verification
- Node syntax checks for application and service worker passed.
- Chromium with injected HTML/CSS/JS and simulated storage: 11 discovery checks; all 100 exercise lesson renders; 12 discovery layout combinations; four phone widths checked for sticky close, lesson tabs and top-layer notifications; navigation restoration, dialog replacement, Escape and reduced-motion checks passed. No observed JavaScript runtime errors in these tests.
- All 107 WebP assets decode; all 115 listed cache paths exist. No real-device, live hosting, service worker installation or full training regression testing claimed.

## Upgrade
Export personal data privately before replacing repository files. Extract the ZIP at the GitHub Pages repository root, retaining assets/ and .nojekyll. Do not upload your private backup into a public repository.

---

# FITFORM 57.0 — Violet Discovery

## Release notes
- Redesigned Explore library with All, For you, Saved and Practiced collections, a single expandable refinement panel and live result counts.
- For you respects the saved equipment, experience, location and exercise exclusions, then ranks matching exercises using goal, favorites and recorded practice. This is not a readiness assessment or a new workout prescription. All remains a reference library.
- Search includes movement family, muscle, equipment and exercise names; refine by category, equipment, difficulty, muscle and 35 movement families. Sort by best match, name, easier first or most recent recorded practice. Practice excludes empty and future-dated logs.
- All existing exercise IDs, training features, 107 WebP assets and storage schema retained. Cache version 57.0.0.

## Verification
- Node syntax checks and Chromium with injected HTML/CSS/JS and simulated storage: 11 targeted discovery checks, collection switching, filter reset, combined search, sorting, pagination and 100 exercise lesson renders. Twelve component layout checks across four phone widths (320, 360, 390 and 430 px). No observed JavaScript page errors in these tests. All 107 WebP files decode and 115 declared cache paths exist.
- Screenshots use synthetic profile and training records with embedded local images. Full training regression, physical devices, live hosting and offline installation remain unverified. Exercise guidance and images are not independently professionally validated.

## Deploy
Back up training data privately. Extract every file into the existing GitHub Pages repository root. Do not upload private backups to the public repository.

---

# FITFORM 56.0 — Violet Visual Intelligence

## Release notes
- Performance activity bars are selectable, showing exact date ranges, logged workout and endurance minutes and unique active days. Uses existing 7/28/84-day windows.
- Exercise-specific strength charts show daily maximum positive logged load or highest reps at a selected recorded load. No synthetic values, estimates between dates, or automatic progression recommendations. Zero logged external load is not a measure of body mass or resistance-band tension.
- Expandable daily activity heatmap indicates recorded minutes, not readiness or training quality. No record is not proof of inactivity.
- Existing storage schema and all photographic assets unchanged. Cache version 56.0.0.
- Verification: Node syntax checks, Chromium injected HTML with simulated localStorage: 8 targeted calculation checks, activity and strength chart controls, 12 period/phone-width layout combinations, 100 exercise lesson renders, 107 image decodes and 115 cache paths. No page errors observed in these tests. Full training regression, physical devices, live deployment and offline installation not verified. Screenshots use synthetic test records, not user data.

Extract all files into the GitHub Pages repository root. Keep private training backups outside the public repository.

---

# FITFORM 55.0 — Violet Flexible Week

## Release notes
- Manage the current Monday–Sunday calendar from Today, Train, universal search or the studio directory. Move an unlogged planned session to an unoccupied date today or later in the same week; move it back if the original date is still available.
- Preserve the original plan slot ID and actual logged training dates. The next workout ordering and Today calendar reflect the moved date, and the session brief shows its scheduled date. No automatic catch-up sessions or changes to training volume, recovery phases or regular training days.
- Block scheduling while a strength or endurance session is active/saved, or storage is blocked. Validate moved-date records and reject overlapping slots during backup validation. The optional `studio.schedule55` field is compatible with older backups; overrides expire next Monday and are ignored if the underlying weekday set changes.
- Cache version 55.0.0. Extract all files into the GitHub Pages repository root. Keep private training backups outside the public repository.

## Verification
- Chromium with injected HTML/CSS/JS, simulated local storage and a fixed Monday test clock: interactive move/restore, calendar and brief routing, 13 targeted checks including collisions, logged-slot protection, saved-session protection, malformed backup rejection, date identity and week rollover. Eight mobile layouts at 320, 360, 390 and 430 px.
- Previous program collections regression: 288 preset combinations, equipment and symptom safeguards, saved-session protection and eight further layout checks. All 100 exercise lessons rendered in both suites. No observed JavaScript page errors. 107 WebP assets decode and 115 cache paths exist.
- Scheduling is intentionally limited to the current week; no push notifications, external calendar sync, automatic recovery optimization or cross-week rescheduling. Live hosting, real-device persistence/offline installation, full training regression and professional fitness validation remain unverified.

---

# FITFORM 54.0 — Violet Program Collections

## Release notes
- Six home/gym starting points: home foundations, home dumbbell strength, home band training, gym machine foundations, gym free-weight strength, and gym aerobic base.
- Filter by location, preview the generated week and confirm equipment before applying a preset. Program presets change only profile location, goal and equipment; they use the existing rule-based planner rather than six independently authored programs.
- Today’s check-in still takes priority for venue and recovery. Previously selected daily equipment is intersected with the new profile equipment to prevent obsolete gear from being prescribed. Review the check-in after switching. Existing saved routines are preserved; their eligibility is still assessed using the current profile.
- Switching is blocked during saved or active strength/endurance sessions. No new storage schema. Offline cache version 54.0.0.

## Verification
- Chromium using injected HTML/CSS/JS and simulated browser storage: 288 preset combinations across four experience levels, four session frequencies, three durations and six presets. Checked duration, equipment eligibility and duplicate movements. Filters, expandable weekly preview, explicit confirmation, profile update, stale-equipment exclusion, symptom warning and saved-draft protection passed. Eight mobile layouts (320, 360, 390, 430 px); 100 exercise lessons rendered; no observed page errors.
- 107 WebP assets decoded and 115 offline cache paths verified. Physical-device testing, hosted/offline installation and comprehensive training regression remain unverified. Programs and photos are not professionally validated.

---

# FITFORM 53.0 — Violet Technique Field Guide

## Release notes
- A distinct common-mistake and corrective practice cue for each of the 100 existing exercises.
- Equipment-aware preparation reminders and an optional three-item checklist in the Guide section. Checklist state is temporary and resets when the exercise lesson is reopened. It does not certify safety, measure technique, or change workout eligibility or intensity.
- All prior photographs, three photographic position pairs, schematic motion controls, training logic and saved-data schema retained.
- Black-and-purple theme, accessible native checkboxes, expandable preparation panel, and live checklist status. Cache version updated to 53.0.0.

## Verification
- Chromium with injected HTML/CSS/JS, simulated local storage and embedded test images: all 100 new guide mappings and existing photo/motion lesson views; 16 mobile layout checks (320, 360, 390 and 430 px); checklist check/uncheck, reset and tab switching; 11 existing coach answer smoke checks. No observed JavaScript page errors.
- JavaScript syntax checked; all 107 local WebP images decoded; all 115 declared cache paths exist.
- New cues are editorial practice reminders, not professionally reviewed or clinically validated. No automatic form assessment. Full training regression, real device testing, live hosting and actual offline installation remain outstanding.

## Deploy
Back up your training records privately. Extract the ZIP and upload the files at its root to the existing GitHub Pages repository, keeping the same website origin/path. Include app.js, app.css, service-worker.js and assets/. Do not upload personal backup files to a public repository.

---

# FITFORM 52.0 — Violet Photographic Motion

## Release notes
- Two-position photographic sequences for bodyweight squat, glute bridge and dumbbell biceps curl.
- Six new local WebP images; switch between positions or compare them side by side in Motion. Original schematic controls remain available.
- Updated cache version and 115 cache paths. All 101 existing photo assets are unchanged.
- AI-generated still references, not professional technique verification or motion capture. One unsuitable promotional mockup was excluded.

## Verification
- Chromium with injected HTML/CSS/JS, simulated local storage and embedded sequence images: 100 lesson views, 3 sequence mappings, 12 mobile layout checks, position and comparison controls, and 11 coach answer smoke checks passed; no page errors observed.
- All 107 WebP files decoded, 115 cache paths exist, JavaScript syntax checked.
- Full training regression, actual service-worker installation, deployment, physical-device testing and professional exercise validation remain outstanding.

---

# FITFORM 51.0 — Violet Dialogue

## Release notes
- Guided local coach conversation with 11 topics, optional exercise selection and explicit topic confirmation.
- Uses profile, current check-in, recorded activity and existing progression rules.
- Follow-up topics and links to the relevant tools. Up to six turns held in page memory; clear or refresh to remove. No external service or API key.
- Possible symptom language restricts conversation to safety guidance; current check-in takes priority. Keyword matching cannot reliably understand all questions, symptoms or negation. This is not generative AI or medical advice.
- Black-and-purple theme, previous data schema and 101 photographic assets retained.

## Tested in this release
Chromium with injected HTML and simulated storage: all 11 topic answer paths, unclear-topic confirmation, escaped input, exercise links, follow-ups, symptom priority, clear conversation and four mobile viewport widths; all 100 exercise lesson renders. No observed page errors in these tests. All 101 WebP assets decode and match version 50. All 109 cache paths exist. JavaScript syntax checked. Live hosting, service-worker installation, real mobile devices, full strength/cardio regression and independent professional validation not tested in this release.

## Deployment
Privately export your current backup. Extract the complete ZIP into the root of your GitHub Pages repository, keeping assets in their folders. Enable Pages from the main branch root. Do not upload personal backup files to a public repository.

---

# FITFORM 50.0 — Violet Titanium Edition

Mobile-first black-and-purple personal fitness app for GitHub Pages.

## This release
- Completed, unsaved strength workouts now have one prominent review action on Today, rather than competing with a resume action. Existing resume controls redirect to summary review for completed drafts, including during a symptom pause.
- Session completion requires an explicit effort rating and feedback when working sets are recorded. No positive rating is preselected. Existing discomfort-stop feedback remains supported. Empty sessions can still be discarded through the summary.
- The save-retry backup button is explicitly non-submitting. Existing atomic completion, validation and stale-tab safeguards are retained.
- Refined summary spacing, touch controls, keyboard focus, reduced-motion CSS, date refresh on render and release branding. Cache revision 50.0.0. No changes to data schema, exercise catalog or photo assets.

## Verification
- Chromium with injected HTML and simulated localStorage: 24 layout checks (six main views at 320/360/390/430 px), 100 exercise lesson renders, six targeted progression scenarios (candidate, old dates, mixed loads, missing RIR, demanding session, discomfort) and increment limits. Explicit feedback validation, simulated quota failure, non-submitting backup action, retry with one history entry, and finished-draft review passed. Zero observed page errors in these checks.
- Node syntax checks, all 101 WebP assets decoded and byte-identical to v49; 109 precache paths verified. ZIP integrity checked.
- Direct local HTTP navigation blocked by the environment. Actual browser persistence, service worker installation, real devices, live hosting, full regression suite and independent exercise/accessibility validation remain unverified. No measured speed claim. Coaching is rule-based, photographs AI-generated and movement guides schematic.

## Deployment
Export a private backup first. Extract and upload all files and folders to the root of the same GitHub Pages repository. Keep the existing origin to retain browser data. Never upload your private backup to a public repository.

---
## Previous release notes

# FITFORM 49.0 — Violet Assurance

## This release
- Completed strength workouts now commit the history record and clear the draft in one storage write. Failed writes preserve the last saved snapshot and the completed session, offer retry and export, and do not report success. Finished drafts can be reviewed without resuming exercise, including during a symptom pause.
- Every local storage write validates a detached JSON snapshot against the existing backup schema. Invalid data leaves the previous stored snapshot intact. Transient failures can be retried; stale-tab and unreadable-record protection remains. This is not an atomic cross-tab locking protocol.
- Draft persistence writes one snapshot rather than two. Export includes current workout or endurance timer progress, uses compact JSON, and warns if a recovery copy may not be restorable. Active endurance blocks restore, clearing data and profile edits as appropriate. Workout summary time stops when opening the finish dialog.
- No schema changes; all 101 photo assets byte-identical to v48. Cache version 49.0.0.

## Verification
- Chromium with injected HTML and simulated storage: quota failure, retry, single-write completion, duplicate prevention, invalid data rejection, stale-tab rejection, backup validation, symptom preservation and finished-draft review. No observed JS runtime errors in these checks.
- Regression scripts: 100 exercise lesson renders, 16 lesson layout checks, motion and keyboard controls, live workout at four widths plus a short viewport, set logging, timer transition, draft persistence, weekly coaching interactions and 648 periodization cases. The separate strength-progression script did not finish within the test run; do not count it as passed. 
- Node syntax, 109 cache paths, 101 image decodes and ZIP integrity checked. Live hosting, real browser storage, offline install, physical devices, full regression testing and independent exercise/accessibility validation remain unverified. No measured speed claim. Coaching is rule-based; photos are AI-generated, and motion guides schematic.

## Deployment
Export your data before upgrading. Extract all files and folders to the root of the same GitHub Pages repository. Keep the existing origin to retain browser data. Do not upload backups to the public repository.

---
## Previous release notes

# FITFORM 48.0 — Violet Focus

Mobile-first, black-and-purple personal training app for GitHub Pages.

## Version 48
- Working-set inputs and movement timers appear first in live training. Detailed guidance is expandable; safety reminders remain visible.
- Navigation DOM is reused when the view is unchanged; keyboard focus moves to the first newly revealed exercise when expanding the library.
- Short viewports use an in-flow workout action bar instead of a fixed overlay.
- Existing data format, workout logic and 101 photo assets unchanged.
- Tests: four live workout phone widths, short viewport, set logging with RIR, rest transition, draft saving, guide toggling, navigation reuse, library expansion focus; 100 lesson renders, 16 lesson layout cases, motion controls and keyboard tabs. No observed JS runtime errors in these checks. JS syntax, 109 cache paths and image files validated.
- Tests used injected HTML in Chromium and simulated local storage. Real device, actual keyboard behavior, live hosting, offline install and full application regression are not verified. No measured speed claim. Photographs are AI-generated and the coaching engine is rule-based; neither is independently professionally validated.

## Deploy
Back up your existing training data. Extract the entire ZIP into the repository root (including assets, app.js, app.css and service-worker.js). Enable GitHub Pages from the main branch / root.

---

## Previous release documentation

# FITFORM 47 — Violet Movement Academy Pro

## Version 47
- Four focused lesson tabs: Guide, Motion, Muscles, Explore (related movements and recorded performance). Original instructional content, images and motion controls retained. Guide is the default; an explicit shortcut opens Motion.
- Keyboard-accessible tab navigation, visible selection, sticky controls, automatic playback stop when leaving Motion, and improved photo and instruction layout.
- Removed 26 leftover HTML style tags from the standalone CSS file; updated device-status version text, page title and cache revision to 47.0.0.
- Verification: Chromium with injected HTML, standalone CSS and simulated storage; 100 lesson renders, 16 mobile tab layouts (320/360/390/430 px), comparison, playback stop and keyboard navigation passed without observed JavaScript errors. Weekly review regression passed. All 101 images decode and are byte-identical to v46; 109 offline cache paths verified. Node syntax checks passed.
- No data-schema changes. Photographs remain AI-generated static references; motion previews are schematic, and fitness guidance is rule-based. Full training regression, independent fitness/accessibility review, physical-device testing, live hosting and actual offline installation remain unverified.
- Deploy: back up your data, extract all files and folders to the root of your existing GitHub Pages repository.

---

# FITFORM 46 — Violet Coach Experience

## Version 46 — Weekly coaching review
- Coach, universal search and the studio directory now include a weekly coaching review. Defaults to the last complete Monday–Sunday week, with the current partial week and up to twelve prior weeks available. Complete weeks compare against the preceding complete week; current partial week does not display a potentially misleading comparison.
- Reports logged workout minutes, separately timed endurance minutes, unique active dates, resistance sets/holds, effort coverage, demanding days and reported recovery. Future-dated entries are excluded from this review.
- Optional dated feedback and a private 300-character reflection are stored locally in `studio.review46`. Existing backups without this optional field remain valid. Feedback is editable and clearable. Backup validation rejects unsupported feedback and malformed records.
- Today's safety check and recent recovery constraints take precedence. Feedback suggests a user-confirmed action; no program, load or check-in is automatically altered. Free text is not interpreted. Rules are not medical assessments or professionally validated prescriptions.
- Verification: Chromium injected HTML and simulated local storage, weekly totals and unique dates, previous-week comparison, future record exclusion, feedback branches, symptom and recovery priorities, valid old backup and invalid feedback rejection, save/clear, date navigation and check-in routing, four mobile widths. Re-ran 648 periodization cases and 15 progression checks with 16 previous dialog width checks. No observed JavaScript errors. All 101 WebP assets unchanged; all 109 cache paths verified. Physical devices, real storage persistence, live deployment, actual offline caching and comprehensive fitness validation remain unverified.
- Deploy: back up your training data, extract the ZIP and replace all files and folders in your public GitHub Pages repository. Cache revision 46.0.0.

---

## Previous release notes

# FITFORM 44 — Violet Strength Intelligence

## What changed
- A searchable strength review in Coach, Progress and universal search; filters for all planned/logged movements, progression candidates and logged exercises.
- A detailed exercise history and decision evidence panel; review the actual prescription during a live workout. History-only exercises do not receive a load suggestion.
- Both comparable dates must be in the past 14 days (including today). Existing safeguards for symptoms, recovery, recent demanding sessions, consistent loads, required sets, repetition targets and recorded effort remain in effect.
- Optional equipment-increment calculator for comparable external weights: a positive increase up to 5% is accepted as a conservative product limit, not a prescribed training target. No changes to workout values are made. No conversion of bands/bodyweight to kilograms.
- Existing data schema and photographic assets unchanged. Update cache version to 44.0.0.

## Verification for this release
- Chromium with injected HTML and simulated local storage: 15 targeted progression and backup checks passed, search and candidate filter passed, calculator accepted/rejected increments as expected, 8 dialog layout checks (320/360/390/430 CSS px), live-workout entry and preservation of entered load/repetitions passed. No JavaScript errors observed in these tests.
- This is a rule-based coaching tool, not a validated fitness prescription. Live hosting, real-device behavior, offline installation and full previous-feature regression testing remain unverified. Exercise images are generated static references, not professionally validated demonstrations.

## Deploy
Back up your records through the app before upgrading. Extract the ZIP and upload all files and directories to the root of the same GitHub Pages repository, including app.js, app.css, service-worker.js and assets. Keep the same site origin/path for existing data. Enable Pages from main / root if not already enabled.

---

## Previous release notes (historical)

# FITFORM 43 — Violet Movement Match

Version 43 groups the 100 catalog movements into 35 conservative movement families. Automatic substitutions stay within the original family, exercise type and catalog difficulty, and respect the current equipment and exclusions. If no eligible close match exists, that movement is omitted; review the resulting workout. Live substitutions are available only before beginning the exercise or its preparation sets. Search and filters surface eligible alternatives, and a confirmation screen reviews setup and retained set/time targets. The new exercise starts with blank repetition, weight and RIR fields; the stored routine is unchanged. Replacements do not establish equivalent loads or medical suitability. Lesson alternatives use the profile equipment.

## Verification for this release
- Chromium with injected HTML, embedded test images and simulated local storage: 100 family assignments, 314 candidate pairs, 72 daily-equipment adaptation configurations, 216 standard workout configurations, 27 cardio duration configurations and 100 exercise lesson renders.
- Swap filters, confirmation, stale equipment revalidation, duplicate prevention, symptom restrictions, preparation-set restrictions, session draft and backup validation; 8 new layout checks (320, 360, 390, 430 CSS px). Prior routine builder, individual rest and duplication tests rerun.
- 101 unchanged WebP assets decoded, 109 cache paths checked.
- Live deployment, actual offline caching, actual device storage, physical phones and independent fitness/technique review are not verified.

Deploy the extracted files to the repository root; retain the existing origin and path for existing browser data. Back up training history before upgrading.

---

# FITFORM 42 — Violet Workout Studio

Extract all files into the root of your GitHub Pages repository. Back up your training records before updating. All training records remain local; no paid backend or API is required.

## Version 42
Search eligible exercises by name, equipment and muscle. Set individual resistance rest intervals from 30 to 300 seconds; select up to four sets for intermediate/advanced profiles, three otherwise. Reorder, edit, remove and duplicate routines. Live duration estimate uses about three seconds per repetition with a minimum 40 seconds per set, excluding added warm-up and cool-down. Actual duration varies. Rest periods are preferences, not a requirement to resume before ready. Daily equipment, safety, recovery and time restrictions still apply. The optional rest field is validated on backup import; older routines without it default to 90 seconds. Save failure leaves the form open.

## Testing
Node syntax checks passed. Chromium tests with simulated storage and embedded images passed: routine search, editing, duplication, ordering, duration estimates, backup validation, recovery/time/equipment adaptation, symptom gating, session creation, and a logged set starting its customized 150-second rest timer. Four builder phone widths and eight home/directory layout checks passed. Regression checks: 216 plan eligibility configurations, 27 cardio duration configurations, 100 lesson renders, six studio routes, image fallback and dialog focus. No runtime errors observed in passing tests. 101 image assets decoded and match version 41. All cache paths and ZIP integrity verified. Real hosting, actual storage persistence, offline installation, physical-device tests, full workout regression and professional fitness/accessibility validation remain unverified. The coach is rule-based; photographs are AI-generated references.

---

# FITFORM 40 — Violet Elite

Mobile-first, dark black-and-purple personal fitness web application. No server or API key is required. All records are stored locally in the browser.

## Deploy on GitHub Pages
Back up your personal data in the current app before replacing files. Extract this ZIP into the repository root (not into a nested folder), including `index.html`, `app.css`, `app.js`, `service-worker.js`, `manifest.json`, icons, `.nojekyll` and the complete `assets` folder. In GitHub repository Settings → Pages, deploy from the main branch, `/ (root)`. Use HTTPS. If an earlier version remains cached, use the existing Data Care update controls when no workout is running.

## Version 40 changes
- Separate local CSS and JavaScript files, relative URLs, and versioned offline precache. Cache installation requests fresh responses rather than relying on stale HTTP cache. Navigation fallback limited to the app entry paths.
- On-demand vector fallback only when a catalog image fails; existing exercise guides retained.
- Improved dialog heading focus when replacing a dialog, named main views, live exercise result counts and keyboard focus visibility.
- Device status in Profile, including connection, offline controller status, storage and image coverage. Updates deferred during active strength or endurance training.
- 100 exercise reference photos plus home photo unchanged; prior local data schema and training tools retained.

## Verification for this release
Node syntax checks for app.js and service-worker.js. Chromium injected HTML with simulated storage and embedded photos: 216 combinations of goal, level, equipment and duration checked for eligible unique exercises; 27 endurance mode/duration combinations checked for exact duration; all 100 lesson renders checked; 8 mobile layout checks across 320/360/390/430; six studio routes, five main views, search, preflight, safety pause, saved cardio route, profile status, deferred image fallback and dialog focus checks passed with zero observed page errors. All 101 WebP assets decoded and matched version 39 byte-for-byte. All 109 cache paths exist; ZIP integrity checked. Local HTTP navigation blocked by the test environment; real storage, service worker installation/update and offline behavior, physical devices, comprehensive training workflows and professional exercise validation remain unverified. No measured speed benchmark or independent accessibility audit. AI-generated static photo references and schematic movements are educational, not professionally certified demonstrations. The coach is rule-based.

---

## Previous development notes

# FITFORM 39.0 — Violet Mobile Experience

- Consolidated Today screen: prominent training brief, compact four-tile studio hub, weekly rhythm and coach briefing.
- Grouped directory of 16 existing tools, plus searchable All studios shortcut.
- Saved endurance sessions receive the primary action when appropriate; a symptom pause takes precedence.
- Refined dark violet surfaces, readable controls, focus and mobile navigation; no data schema changes.
- All 101 original WebP assets are byte-identical to v38. Service worker cache advanced to 39.0.0.

## Verification for this release
Chromium with injected HTML, simulated localStorage and embedded photo bytes: home and directory checked at 320/360/390/430 CSS pixels; six specialist routes, five main views, directory search, workout brief, symptom pause and saved endurance route exercised without observed JS page errors. All 101 local images decoded, all 107 cache paths checked. Actual hosted navigation was blocked by the environment; real storage, offline install, full workout regression and physical-device testing not performed.

## Deployment
Back up via Profile → Data care. Extract this ZIP and upload its contents at repository root, including assets and .nojekyll. Enable GitHub Pages from main / (root). Keep the same repository URL for existing browser storage.

---

# FITFORM 38.0 — Violet Motion Intelligence

## Release 38
- QA: Chromium with injected HTML and simulated storage: 100 lesson renders, 12 continuous geometries, playback and accessibility controls, 12 mobile layout checks; previous Lifestyle Studio interactions passed. 101 image files and 107 offline paths checked. Actual device behavior, live hosting, offline installation and full strength/endurance regression not verified.
- Twelve continuous schematic previews (six added: hip hinge, dumbbell Romanian deadlift, bodyweight good morning, single-arm overhead press, bent-knee crunch, dumbbell triceps kickback).
- Adjustable two-, four- and six-second study cycles, optional repeat, pause/resume, reset, and manual position exploration. Study speeds are not exercise prescriptions.
- Original 100 static AI-generated exercise references, two-position guides, muscle maps and prior training features retained. No personal data schema changes.
- Reduced-motion preference disables automatic playback; manual positions and comparison remain available.
- These are simplified vector demonstrations, not professionally validated anatomy or motion capture.

# FITFORM 37.0 — Violet Lifestyle Studio

## Release 37
- Five optional habits with Done, Skip and Clear states; seven-day date navigation and private daily reflections.
- Flexible rolling seven-day activity intentions (active days and logged activity minutes), calculated from existing workout and endurance logs. These are not measured steps or moderate-intensity minutes.
- Recovery-aware guidance prioritizes symptom pauses, and habits never alter exercise prescriptions.
- Lifestyle data is optional in the existing studio data structure; older backups remain accepted. Back up before upgrading.
- Verified in Chromium with simulated local storage: habit toggles, editing previous dates, reflections, preferences, backup validation and rejection of invalid goals, symptom and low-energy advice, eight mobile layout checks (320/360/390/430px), and existing dashboard period control. No observed JavaScript errors in these checks. Full regression testing, real devices, browser persistence and live offline installation not verified.
- Extract all files to your GitHub Pages repository root. Keep all assets and .nojekyll.

---

# FITFORM 36 — Violet Performance Command Center

## Version 36
The Progress tab now opens a unified performance dashboard. Choose rolling 7-, 28- or 84-day periods, including today. Workout minutes and separately timed endurance minutes are stacked in the activity chart; distinct active dates are counted once even when both are logged. Prior-period comparisons use adjacent equal-length date windows. Resistance sets and holds follow the Muscle Atlas tagging rules and exclude separate warm-up records. Reported energy and sleep averages use only recorded observations. Assessment tiles count assessment types with entries in the selected period. Existing detailed charts and muscle atlas remain accessible under an expandable section. Direct shortcuts lead to six existing studios and the Coach. The new view is read-only; no storage schema migration is required.

### Verification
- JavaScript syntax checked with Node.
- Chromium emulation with simulated localStorage: empty dashboard, known-data totals, overlapping dates, prior period, baseline count, all three reporting periods, 12 mobile width/period checks (320, 360, 390, 430 px), six detail links, expandable detail preservation, coach navigation, symptom and lighter-day messages passed. No observed runtime errors.
- All 101 WebP assets decoded and all 107 service worker cache paths exist.
- Previous full training regression, live hosting, physical devices, real browser persistence and offline installation not tested in this release. Images are generated reference images, not professionally validated technique demonstrations.

### Deployment
Back up data via Profile / Data Care before replacing the existing GitHub Pages repository contents. Extract the ZIP at the repository root and retain `.nojekyll`. Use Settings → Pages → Deploy from a branch → main → / (root). The scoped service worker cache version is 36.0.0.

---

# FITFORM 35 — Violet Assessment Studio

## What's new
- Four optional, capped personal movement baselines: five comfortable chair rises, five minutes of easy walking, ten seconds of supported balance, and a subjective seated rotation rating.
- Dated results, effort and optional setup notes; personal first/latest comparison, history, correction/deletion and CSV export.
- New checks require a current ready check-in and no saved strength/endurance session. Symptom and lower-recovery states block new checks; old records remain accessible.
- Coaching suggestions link to existing training preferences without automatically increasing weights or prescribing intensity from results.
- Assessment data is stored under the existing local studio object and validated when restoring backups. Existing backup files need no new fields.
- Offline cache version 35.0.0. All existing black-and-purple assets and prior features retained.

## Verification for this release
JavaScript syntax checked using Node. Chromium with injected HTML and simulated local storage: four new record flows, correction/deletion, backward-compatible backup validation, invalid-value rejection, symptom and low-recovery gating, and 12 layout checks (320, 360, 390, 430 px across three screens). No observed page errors in these checks. Direct file navigation was blocked by the test environment. Actual CSV downloading, live GitHub Pages, physical devices, service-worker installation and full prior-feature regression testing remain unverified. These checks are optional movement records, not standardized or clinically validated fitness assessments. Photos are AI-generated visual references, not professionally validated technique demonstrations.

## Deployment
Back up your existing data first. Extract the archive, upload its contents at the repository root and enable GitHub Pages from the main branch, root folder. Existing storage is retained when the same browser and site origin are used, subject to browser storage behavior. No backend or API key required.

---

## Earlier release documentation

# FITFORM 34.0 — Violet Measurement Studio

## Release 34
- Optional body weight (kg), waist, hips, chest, upper arm and thigh (cm) measurement history. Open from Progress, Profile or universal search.
- Four-week, twelve-week, one-year and all-time views. Charts use actual dates, not invented measurements; the latest and first entry in each period are compared without judgment.
- Date-specific create/edit/delete, replacement confirmation, metric-specific input bounds and future-date checks. The existing weight history is shared rather than duplicated. Other measurements use optional `studio.body34` data, included in existing JSON backups.
- Optional weekly/monthly measurement preference, without notifications or weight targets. Measurements never change exercise intensity.
- CSV export of dated measurements; handle exports privately. Browser storage is not encrypted.
- All existing assets and training features retained; service worker cache updated to 34.0.0.

### Verified in this release
Chromium with injected HTML and simulated localStorage: logging two waist entries, editing/deleting an entry, chart and delta calculation, weight history retention, preference persistence within the simulated session, v33-compatible and v34 backup validation, malformed measurement rejection, invalid and future-date input rejection. Studio and entry form checked for horizontal overflow at 320, 360, 390 and 430 CSS pixels (8 checks). No JavaScript page errors observed. ZIP integrity and asset presence checked. Actual download interaction, real storage, full training regression, live hosting, offline caching and physical-device testing were not verified.

### Deploy
Back up existing data in Profile. Extract all files, including `.nojekyll`, into your GitHub Pages repository root and publish from the main branch.

---

# FITFORM 32 — Violet Endurance Studio

New in v32: dedicated Endurance Studio accessible from Today, Train, Progress and global search. Choose an eligible movement and easy recovery, steady aerobic or gentle intervals. Session length and style respect the daily check-in, experience level, time and equipment. Guided warm-up, main activity and cooldown; explicit start/pause/next per phase; timer pauses when leaving or hiding the screen. Save partial activity or resume a compatible same-day session. Stop for symptoms marks the daily check-in as paused. Logged endurance time, reported effort and notes are stored in `studio.cardio32` inside the existing backup format. These standalone sessions do not award strength workout calendar credits or add resistance sets; cardio embedded in a regular workout remains separate. No heart-rate or distance sensing. Timer cannot guarantee locked-screen or background activity tracking. Back up before replacing files. Prior versions do not validate the new cardio fields.

Intensity reference: https://www.cdc.gov/physical-activity-basics/measuring/index.html (talk test). General fitness education, not medical clearance.

Verification: Chromium injected HTML with simulated localStorage (normal HTTP navigation blocked); 27 duration/mode combinations, cardio session preview/start/pause/resume/partial save/history, symptom stop and recovery restrictions, old-format and malformed backup checks, four mobile widths (320, 360, 390, 430). No observed JS runtime errors in these checks. Previous full training regression, physical-device behavior, actual browser storage, offline installation and live hosting not verified in v32.

## Previous release notes

# FITFORM 30.0 — Violet Collection

Black and purple mobile theme, 96 photographic exercise references, 100 exercise guides. Back up personal data before replacing repository files. Extract the ZIP into the repository root and enable Pages on main / (root). No backend or keys required.

See PHOTO-README.md and REMAINING-PHOTOS.md.

Version 30 checks: JavaScript syntax (app and service worker), all 96 exercise WebP files decoded, 103 cache paths exist, and 100 exercise lesson views rendered in Chromium (390px, injected HTML and simulated storage); 96 photo sections, zero observed runtime errors. Live navigation blocked by the test environment; offline installation, real storage, device behavior, and full training regression remain unverified.

---

# FITFORM 29.0 — Violet Studio

Black and purple mobile theme, 93 photographic exercise references, 100 exercise guides. Back up personal data before replacing repository files. Extract the ZIP into the repository root and enable Pages on main / (root). No backend or keys required.

See PHOTO-README.md and REMAINING-PHOTOS.md.

---

# FITFORM 20 — Flagship

Mobile-first, dark-only, static training studio for generally healthy adults. All 100 exercises, saved routines, 12-week journeys, coaching, workout tracking and local data care are retained.

## Changes in 20
- New session brief presents estimated time, movement count, resistance sets, equipment and daily check-in status together. Primary action appears before the detailed exercise list. Expand the explanation of personalization when needed.
- New generated and custom workouts require a current daily check-in with an explicit symptom response. Saved workouts also require a check-in on a new day. Completing the check-in from a launch returns to a review instead of silently starting. Reported symptoms prevent training; this is not medical clearance. Existing saved sessions are not automatically rewritten, and users should not perform incompatible movements.
- Weekly calendar distinguishes actual logged dates from scheduled plan-slot credit. Selecting a date displays sessions recorded on that date and the corresponding planned slot separately. Plan previews use today's conditions, not predictions for future dates.
- Same exercise IDs, localStorage key and schema as v19. No new external services, telemetry, account or API. Service-worker cache version 20.0.0.

## Verification in this release
Chromium mobile emulation with injected HTML and simulated localStorage: new workout check-in and symptom gate, adapted preview, custom routine launch, saved-workout resume, moved-session calendar, 100 exercise lesson renders, 288 automatic-plan configurations, progression evidence and completed-week comparison, coaching questions and lighter-day controls, onboarding and search, preparation sets, set copy and undo, notes, rest timer pause/resume/expiry and history review. 120 viewport checks across the six test suites (320–430 px). No page errors observed in these checks. JavaScript syntax and ZIP integrity checked. Live hosting, actual browser-storage persistence, offline installation, physical-device behavior, professional fitness review and usability testing with real users are not verified. The coach remains rule-based; movement diagrams are schematic, not clinically validated anatomy. This is not a claim of an award or market leadership.

## Deploy / update
Back up your training records in Profile → Data Care before updating. Extract all ZIP contents into the root of your existing GitHub Pages repository, replacing matching files including the service worker. Preserve `.nojekyll`. GitHub Pages source: main / (root). If the previous version is cached, check for updates in Data Care or close and reopen the site after the new worker is installed. Keep the same site origin to retain local records. No paid hosting or API required.

---

## Earlier release notes (historical)

# FITFORM 19 — Exercise Encyclopedia

Dark-only mobile-first static fitness application. This release grows the library from 74 to 100 movements while retaining existing exercise IDs (0–73), the previous browser-storage key and the data model.

## Changes in 19
- 26 new exercises spanning resistance bands, dumbbells, kettlebells, machines, bodyweight, cardio and mobility. Every new exercise has an original two-position schematic guide, specific setup instructions, safety checkpoint and three technique cues. Resistance movements have primary/secondary muscle tags for the existing atlas. One-sided movements include a per-side logging reminder.
- New-movement shortcut in the Movement Academy, common search aliases, and more relevant related exercises ranked by profile eligibility, muscle overlap, equipment and difficulty. Related movements are educational suggestions, not exact interchangeable prescriptions.
- New movements are available in the exercise library and eligible custom routines. The existing planner may select new movements in its existing movement-pattern categories; isolated accessory movements are mainly for custom routines. Prior plan selections may change as the pool expands.
- All diagrams are embedded in index.html and require no external services. The 26 new demonstrations are two-position diagrams, not continuous animations or professionally verified anatomical images. Existing six continuous schematic previews are retained.

## Verification in this release
Chromium with injected HTML and simulated localStorage: 100 lesson renders, 26 new guides, filter/pagination/search and position comparison interactions, 288 plan combinations checking eligible exercise IDs and exclusions, 25 mobile layout cases (320–430 px). No page errors observed in those checks. Live hosting, actual-device storage, service-worker installation and professional exercise validation are not verified. No claim of a full regression test for every existing feature.

## Deploy
Export your existing training backup. Extract all ZIP contents into the root of the existing GitHub Pages repository, replacing matching files. Keep `.nojekyll`. Use main / (root) as the Pages source. Cache version 19.0.0. If the earlier service worker is active, use Data Care to check for an update. No account, paid backend, API or external image service needed.

---

## Previous release notes

# FITFORM 18 — Everyday Edition

A dark-only, mobile-first refinement of the existing application. This release improves the real onboarding flow, daily check-in, exercise discovery and accessibility, rather than changing the underlying training prescriptions.

- New profiles start with empty age, weight and height fields and explicit level, goal and location choices. The five-step form includes a review before generating a plan; changing the review inputs updates the summary. Gym equipment is no longer silently selected. Machines are disabled for a home-only profile.
- Profile editing is blocked while a workout is active or saved, preventing accidental deletion of an unfinished session by the old profile-save handler. Finish or discard the saved workout first.
- The first check-in each day requires an explicit symptom answer and supports the existing 75-minute session option. Existing safety pauses remain authoritative. The check-in is not medical screening.
- Global search and exercise-library search accept multiple terms in any order, with common equipment plurals normalized. Global search ranks name matches and offers a full-library handoff when there are more than 16 matches. Return from an exercise lesson to the previous search, or clear active library filters with one touch.
- Refined review cards, focus treatment, mobile modal spacing and search empty states. No external dependencies, backend or API added.

## Deploy
Export your training backup first. Extract the ZIP contents to the root of the existing GitHub Pages repository (including .nojekyll), replacing the old files. Pages source: main / (root). Cache version: 18.0.0. The existing local-storage key, schema and origin are retained. If a previous service worker is active, check for updates in Data Care.

## Version 18 verification
JavaScript syntax check, ZIP integrity check, and Chromium mobile emulation using injected HTML and simulated localStorage. New onboarding validation, review editing, equipment selection, explicit symptom answer, 75-minute check-in, safety pause, multi-term search, return to search, filter reset, and saved-workout protection passed. 20 new viewport checks and 95 regression viewport checks at 320, 360, 390, 414 and 430 px. Previous progression-evidence conditions, completed-week comparison, welcome, search, navigation, routines, journeys, coaching topics, lighter-day controls, preparation sets, notes, undo, timers and history review passed. No observed JavaScript runtime errors. Real-device behavior, real storage, live hosting, PWA installation, offline caching, and professional exercise validation remain unverified. Coach is rule-based and illustrations remain schematic. Earlier release notes below are historical.

## Previous releases

# FITFORM 17 — Performance Intelligence

This release adds a Performance Intelligence card to Coach and Progress. The review compares the last four completed Monday–Sunday weeks with the four before them, displaying distinct active days, logged working sets or timed movements, and session minutes; the current partial week is excluded. The movement review uses the first prescription for each distinct resistance exercise in the current automatic plan. Live-session coaching uses the actual current prescription.

Progression suggestions require two distinct training dates in the last 28 days, the newest in the last 14 days, one session per date for the exercise, the same recorded load, at least the prescribed working-set count (minimum two), every set at the upper repetition target, at least two logged repetitions in reserve, manageable reported session effort, and no recent discomfort on either date. A ready check-in is required before suggesting an increase. Lighter training, recovery weeks, symptom pauses, unknown effort, inconsistent loads and inactive profiles take precedence. Positive recorded loads can qualify for a suggestion to consider the smallest available increment; zero-load work uses technique/variation guidance instead. No weights are automatically changed. Preparation sets remain separate. These are conservative local coaching heuristics, not a medical assessment or a guarantee of recovery, training quality or fitness outcomes.

## Deploy
Export your training backup first. Extract the ZIP contents to the root of the existing GitHub Pages repository (including .nojekyll), replacing the old files. Pages source: main / (root). Cache version: 17.0.0. The existing local-storage key, schema and origin are retained. No API keys or external services are required.

## Version 17 verification
Chromium mobile emulation using injected HTML and simulated localStorage: 20 new card/review viewport checks and 75 regression viewport checks at 320, 360, 390, 414 and 430 px widths. Tested progression candidate, mixed load, missing RIR, demanding effort, discomfort, symptom pause, low energy, missing check-in, repeated date and stale evidence, empty history, and exclusion of the partial current week. Previous welcome, universal search, history, routines, journey, workout launch, coach topics, lighter-day controls, preparation sets, notes, undo, timers and history review tests passed. No observed JavaScript runtime errors. Real-device behavior, real storage, live hosting, PWA installation, professional fitness validation and offline caching remain unverified. The coach remains rule-based and illustrations schematic. No external services added. Previous release notes below are historical.

## Previous releases

# FITFORM 16 — Signature Studio

A dark-only, mobile-first refinement of FITFORM 15. The new welcome and Today screens prioritize the next workout, symptom-related training pauses, saved workout resumption, and an interactive weekly rhythm. Week progress counts distinct planned session slots with recorded workouts; calendar checkmarks use actual logged dates. New quick access cards and global search connect users to exercise lessons, routines, training history, coach, preferences, program, and data care. The full journey remains in Train. The top coach shortcut is replaced by search; Coach remains in bottom navigation. All 74 exercises, previous training engine, history and storage schema remain unchanged. No external services or dependencies added.

## Deploy
Back up personal data first. Extract all ZIP contents to the root of the existing GitHub Pages repository (including .nojekyll), then commit the files. Pages source: main / (root). Cache version: 16.0.0. The same local storage key and origin are retained. No paid hosting or API keys required.

## Version 16 verification
Chromium mobile emulation with injected HTML and simulated localStorage: 75 viewport checks across 320, 360, 390, 414 and 430 px widths (35 new layout/shortcut checks, 10 live training checks, 30 coach regression checks). Welcome, workout launch, session preview, search, archive, routines, journey, day details, symptom pause, preparation sets, previous-set recall, notes, undo, rest timing, saved workout resume, history review, coach question confirmation, trends and lighter-day controls passed. Zero observed JavaScript runtime errors. Screenshots inspected for the welcome and Today layouts. Physical-device behavior, live hosting, actual storage, PWA installation and offline caching remain unverified. The coach remains rule-based; exercise visuals remain schematic. Previous release test results below are historical, not fresh v16 tests.

## Previous releases

# FITFORM 15 — Personal Training

This release adds optional, persistent exercise-selection preferences in Train, Coach and Profile. Choose balanced variety, favorite movements, practiced movements (working sets/holds within 84 days), or foundational technique. Select preferred equipment and primary muscle focus. Preferences are soft ranking criteria (equipment first, muscle focus second, movement style third); existing eligibility, location, recovery, time limits, exclusions, and symptom gates remain in force. Automatic plans use these preferences; custom routines remain explicitly user-selected. A workout preview explains its goal, setting, duration, and actual preference matches. Reset to balanced through the preference form. Changes are blocked during active or saved workouts. Existing records retain their storage key; optional studio.preferences15 is validated on load and backup restoration. No external dependencies or APIs.

## Deploy
Extract the ZIP contents into the root of your existing GitHub Pages repository, including .nojekyll. Enable Pages from main / (root) if not already enabled. Export your personal backup before updating. The cache version is 15.0.0. Data stays local to the same browser and origin.

## Verification for v15
Chromium mobile emulation with injected HTML and simulated localStorage: 1,296 generated plan configurations and 1,296 low-recovery/day-equipment adaptations passed eligibility, movement type, time and duplicate checks; preference editing, persistence, backup validation, old backup compatibility, reset, favorite and practiced movement ranking, and workout explanation passed. 60 mobile layout checks including previous coaching and workout features at five widths. Coaching questions, trend review, safety gating, preparation-set separation, previous-set recall, notes, undo, timer pause/resume/expiry and history review passed with no observed JavaScript runtime errors. Physical devices, real storage, live hosting and offline installation remain unverified. Coach is rule-based; diagrams are schematic and not clinically validated. Preferences are not a medical assessment or guaranteed muscle-specific programming.

## Previous release notes

# FITFORM 14 — Motion Studio

New in this release: refreshed original SVG figures across 74 exercises; start/movement comparison; manually scrubbable continuous schematic previews for 6 selected exercises; front/back exercise-specific target-muscle maps for resistance exercises; selected technique checklists; live workout guide shortcut. Animation is opt-in and pauses when the sheet closes or app becomes hidden. The diagrams are not professional anatomical animations, measured activation, or a substitute for qualified instruction. No external image assets or APIs. The original exercise IDs, recommendation engine and storage schema are unchanged.

**Verification for v14:** all 74 lessons and 148 endpoint diagrams rendered in Chromium; six continuous previews tested for finite geometry; playback, manual scrub, comparison, reduced-motion preference, live workout guide, existing coaching, set logging, rest timer and backup/restore regression tests passed. 55 layout checks across 320–430 px widths. Tests used HTML injection and simulated localStorage; live GitHub hosting, physical devices and service-worker installation were not verified. No professional anatomy review was performed.

# FITFORM 10 — Training Journey

Mobile-first, dark-only fitness PWA for generally healthy adults. Extract all files into the root of a public GitHub repository, replacing prior versions. Enable GitHub Pages from main / (root). Export your personal data before updating. Storage remains under the same fitform-v1 key and origin.

## Version 10
- Optional 12-week journey, with Foundation, Build and Consolidate blocks. Each includes a lighter fourth week (weeks 4, 8, 12); both automatic plans and custom routine previews reduce resistance sets. Individual check-ins retain priority. No automatic load increases. Phase guidance builds on the existing workout recommendation engine, not twelve independently prescribed programs.
- Start this Monday (includes sessions already logged that week) or next Monday. Preview any week, view current calendar and record-based statistics. End or restart without deleting workouts; unfinished drafts must be finished or discarded before changing journeys. Older four-week cycles remain active until a new journey is started.
- Goal-specific guidance, current phase in the Coach, and journey statistics in Progress. Completed calendar time is not equivalent to workout completion. Schedule previews reflect current preferences, not historical schedule snapshots.
- All 74 exercises, movement academy, muscle atlas, routine builder and editable history retained. Existing storage schema extended with studio.journey10. Cache version updated.

## Verification
Chromium mobile emulation using injected HTML and simulated localStorage: 1,296 plan-week configurations across 108 profiles and 12 weeks, including 324 lighter-week comparisons; eligibility, schedule count, time limits and timed/repetition types checked. Preview, start date, restart/end, serialized state, custom recovery routine and recorded history statistics passed. Four main views at five phone widths checked. Previous atlas/filter and 324 plan/seed regression cases passed. No observed JavaScript runtime errors. Syntax and ZIP checks performed. Real-device testing, real storage persistence, live hosting and offline installation remain unverified. No clinical or generative AI claims; exercise artwork and guidance remain schematic and not professionally validated.

## Historical release notes

# FITFORM 9 — Muscle Atlas

Dark-only mobile-first static fitness PWA for generally healthy adults. Upload all extracted files directly to the root of a public GitHub repository and enable GitHub Pages from main / (root).

## Version 9
- Interactive front/back muscle atlas covering 11 regions, with 7-, 28- and 84-day reporting windows. The visualization uses recorded primary set/hold exposures; secondary involvement is shown separately. Cardio, mobility and zero-repetition records are excluded. Multiple regions may be counted for one set; this is descriptive, not a measured activation, fatigue, recovery or volume prescription.
- Select a muscle using the map or accessible region buttons, see most logged primary exercises and browse exercises with matching primary or secondary tags. Exercise lessons show the new classification.
- Weekly plan coverage review highlights represented regions and absent movement patterns without requiring extra training or imposing volume targets.
- Automatic plans now draw from the expanded 74-exercise catalog, excluding exercises outside profile eligibility and preferences. Short strength sessions rotate movement patterns across the week. Substitutions preserve timed vs repetition-based movements. Existing prescriptions can change when upgrading, but exercise IDs, local storage key, history and saved routines are retained. Export a backup before updating.
- No additional external assets or API dependencies. Service-worker cache version bumped.

## Version 9 verification
Chromium mobile emulation with injected HTML and simulated localStorage: 324 profile/seed plan combinations checked for schedule length, estimated duration, eligible exercises and timed/repetition type; expanded pool confirmed. Atlas counts and time filtering, interactive map, muscle filter, lesson tags and plan review passed; Progress and Train checked at five widths (320, 360, 390, 414, 430 px). Exercise academy and editable history regression checks also passed. No observed page errors during these tests. Actual storage across reloads, live hosting, offline installation and physical-device behavior remain unverified. The map is schematic, and classifications and exercise demonstrations have not been professionally validated. No clinical or AI coaching claims.

## Previous release notes (historical)

# FITFORM 8 — Movement Academy

Dark-only, mobile-first static fitness PWA for generally healthy adults.

## Version 8
- 74 exercise entries (30 additions) with 148 schematic SVG positions, original IDs 0–43 unchanged. New entries include home and dumbbell movements, kettlebell squat, mobility and accessory training.
- Exercise-specific muscle targets, text search, experience filter, equipment and favorites filters, paginated exercise cards.
- Manual starting/movement position controls and optional alternating two-position demonstration. Respects reduced-motion preferences; no autoplay or external media. This is not a video or biomechanically validated animation.
- Related exercise suggestions prioritize profile eligibility; alternatives are not necessarily interchangeable. New movements are available in custom routines and eligible exercise substitutions. Default automatic plans deliberately keep their original 44-movement pool to avoid changing existing prescriptions.
- New service worker cache version; data key and original exercise IDs retained.

## Verification
Node JavaScript syntax check; Chromium mobile emulation with injected HTML and simulated storage: 74 stable exercise IDs and available pose pairs, pagination, search, difficulty selection, demonstration controls, related navigation, reduced motion, and five viewport widths. Previous history regression checks also performed. No runtime errors observed in these checks. Live hosting, actual storage persistence, physical devices, offline installation, CSV downloads and voice playback remain unverified. The exercise artwork and guidance have not been professionally reviewed.

# FITFORM 7 — Performance Lab

New: searchable training archive, session/set corrections, personal notes, confirmed session deletion, CSV export, and estimated 1RM summaries with limitations. Existing data key and dark mobile UI retained.

Version 7 verification: Node syntax check and Chromium emulation with injected HTML and simulated storage. Search, period filter, edit session and sets, notes, CSV generation, estimated 1RM display, confirmed deletion and archive layouts at 320, 390 and 430 px passed; no runtime errors observed. Actual CSV file download, live hosting, physical devices, offline behavior and real storage persistence were not verified. Previous version test results below are historical, not a full regression run.

# FITFORM 6 — Signature Studio

Dark-only mobile fitness PWA for generally healthy adults 18+. Static GitHub Pages, no backend, registration or API keys.

## Publish / update
Extract the ZIP and upload all files at the root of your public repository. Settings → Pages → Deploy from a branch → main → / (root). Replace existing files including the service worker when upgrading. Existing local browser data is retained on the same origin using the fitform-v1 key; export a backup before updating. A prior service worker may require closing and reopening the site to activate the new release.

## New in version 6
- Personal routine builder: create up to 20 named routines with up to eight exercises each, reorder them, set reps/sets or movement duration, edit and delete. Choose only from your profile's eligible movements. Custom routines count toward the next scheduled workout when saved. The preview filters incompatible equipment, reduces volume for recovery, and prevents a session exceeding today's available time.
- Coach briefing: practical next step based on profile, current check-in, saved workout, training block and session history. No fabricated recovery score.
- Progress dashboard: 7-day, 4-week or 12-week reporting, actual training minutes, active days, effort, RIR logging, previous-period comparison, and self-reported energy and soreness summaries.
- Live set tracker: visually distinguish completed, current and upcoming sets; see logged sets for the current movement.
- Refined dark-only UI, more consistent focus indicators and mobile controls. Existing data key is unchanged.
- Reduced-readiness confirmation when resuming an unchanged saved session.

## Verification for version 6
Chromium mobile emulation using injected HTML and simulated local storage: routine creation, reordering, saving, preview, launching, logging, automatic rest, finishing, reporting period selection, serialized state, equipment filtering, recovery adaptation and pain gate. Six main views at five phone widths (30 combinations) checked for horizontal overflow. No page errors observed during these checks. JavaScript syntax checked with Node. Actual browser navigation was blocked by the test environment, so live deployment, persistence across reloads, PWA installation, offline caching, voice playback, and physical phones remain unverified. Existing SVG exercise diagrams remain simplified and the coach is rule-based, not a credentialed instructor.

## Retained from version 5
- Optional four-week training block: baseline, build, repeat and recovery. The fourth week reduces planned strength sets; no automatic weight increases. Daily recovery check-ins take priority.
- Choose your own training days. If sessions have already been logged this week, the new calendar takes effect next Monday. Existing records are preserved.
- Training coverage chart counts actual logged movement patterns; it does not estimate muscle recovery or prescribe volume.
- Technique cues in the library and during workouts, including breathing, control and unilateral logging guidance.
- Immediate workout safety stop: pauses an active timer, marks the day as paused when confirmed and opens the session summary to save completed work.
- Preserves the 44 illustrated exercises, personalized home/gym plans, daily readiness and equipment adaptation, previous sets, RIR, automatic rest, exercise substitutions, resumable sessions, training journal, history and personal records.

## Privacy & safety
The coach is an on-device rule engine, not a human fitness instructor, generative AI or medical professional. Free text is stored, not interpreted. Illustrations are simplified SVG movement diagrams and have not been clinically reviewed. Browser storage is not encrypted; export and delete controls are in Profile. Stop for pain or concerning symptoms and seek appropriate medical help. Use professional instruction for unfamiliar loaded movements. Training estimates are approximate.

## Sources
WHO physical activity guidelines: https://www.who.int/europe/publications/i/item/9789240014886
ACSM resistance training position stand: https://pubmed.ncbi.nlm.nih.gov/41843416/

## Verification for version 5
Chromium mobile emulation with injected HTML and simulated storage: custom schedule, four-week cycle and reduced strength sets, exercise guidance, rep/load/RIR logging, safety stop and session save, movement coverage, six views at five viewport widths (320, 360, 390, 430, 480 px). No runtime errors observed. Live GitHub Pages deployment, actual persistence, offline installation, voice playback and physical-device testing remain unverified.

## v11.0 — Coach Intelligence

- New dark coach dashboard: 14-day logged-session and demanding-session counts, comparable exercise trends, direct training review.
- Compare best reps at a shared logged load over the four latest distinct dates (at least 14 days apart end-to-end, within 84 days). Only reports unchanged or improved best repetitions. This is not a diagnosis of a plateau, actual strength, muscle recovery, or a training prescription. Differences in equipment, rest, technique and effort can affect comparisons.
- Private question input: keyword matching suggests one of nine structured topics and requires confirmation. Questions are not stored or transmitted. Existing journal functionality is retained. No LLM, paid API or professional instructor is connected; keyword matching can misinterpret context and negation.
- A lighter-day preference reduces resistance volume in new automatic and custom sessions, expires by local date, preserves check-in records, and cannot override a symptom pause. Existing workout drafts must be finished or discarded before changing this preference.
- Progression guard: the previous two comfortable sessions must be on different dates and use the same single recorded load before the existing load-increase suggestion is shown. No automatic load increase.
- Existing `fitform-v1` local storage key retained. New setting lives under `studio.coach11`. PWA cache updated to v11.0.0.

### Verification
Chromium tests with injected HTML and simulated localStorage: question matching, confirmation, empty and seeded trend states, lighter-day apply/remove/expiry, automatic/custom reduced sets, symptom gate, 30 mobile layout checks (six views at five widths), no observed page errors. Regression: 1,296 previous journey configurations, 324 recovery-week comparisons, journey lifecycle, 20 additional mobile layout checks. No physical-device, real storage persistence, offline installation, service worker or live GitHub Pages verification. Exercise illustrations remain schematic; no professional fitness or anatomical review has been performed.

## v12.0 — Live Training Pro

- Live working-set comparison table: previous logged repetitions and load beside the current session, with one-tap copying of previous values. Always confirm actual performed repetitions and load.
- Optional preparation sets (up to five per resistance movement before its first working set). Stored in `warmups12`, separate from working-set counts, progression, personal records and muscle-volume analytics. Preparation sets are displayed in session review and included in the full JSON export, not the existing working-set CSV.
- Exercise-specific notes, previous saved note recall, and an optional session note. Notes are local, not interpreted by the coach. Exercise notes are retained in `exerciseNotes12`.
- Undo the most recent working set while still on the same movement, before another set is logged, including during rest. Finalized session working sets can still be corrected in the existing history editor. Preparation sets are not editable in the history editor.
- Running rest timer saves an absolute deadline and reconciles elapsed time on resume; paused timers remain paused. Background browser audio/notifications and locked-screen timer behavior are not guaranteed. Timed exercise timers still pause in saved drafts.
- Live session elapsed-time readout, refined rest panel, responsive wrapping of exercise actions, and larger bottom padding to keep content clear of fixed workout controls.
- Existing `fitform-v1` data key retained; new fields are additive. Cache version v12.0.0. Back up via Profile before updating.

### Verification for v12
Chromium mobile emulation using injected HTML and simulated storage: working-set comparison/copy, preparation-set separation, note logging, undo, timer pause/resume and simulated expired deadline, session save and review; 10 layout checks for training/rest at 320, 360, 390, 414 and 430 px. Regression tests: coach questions, confirmation, trends, lighter-day setting, safety pause and 30 main-view layout checks at the same widths. No page errors observed in these tests. Live GitHub Pages deployment, actual browser storage persistence, service worker installation, physical mobile devices and locked-screen/background audio remain unverified. No professional fitness or anatomical review has been performed.

## v13.0 — Data & Reliability

- **Data Care** in Profile: dated full JSON export, file selection and validation, backup record counts, explicit replacement confirmation, and persistent storage/update warnings. Restore is replacement, not merge; export the current records before replacing them. Backups are unencrypted and contain personal information.
- Validates stored data before use, including the profile, exercise IDs, logs, body-weight measurements, daily check-ins, schedules, saved routines and unfinished-workout structure. Existing `fitform-v1` localStorage key retained. Unreadable/unsupported data is not silently overwritten; the original raw data can be exported, or a valid backup restored. Unsupported backup shapes are rejected rather than partly imported. Transient undo metadata is reset on reload/restore. No medical or anatomical validation is implied.
- Before writing, compare current localStorage with the last loaded/saved snapshot; storage events warn when another tab changes records. Conflicting writes are blocked until explicit restoration/reset or reload. This is a best-effort stale-tab guard, not atomic concurrent synchronization. A failed save may leave changes only in memory; export before closing. Deleting or restoring explicitly replaces stored records.
- Scoped service-worker cache, cache-first app shell for consistent offline versions, explicit waiting-worker activation from Profile, and keyboard navigation focus improvements. If upgrading from v12, save and close all FITFORM tabs then reopen to allow a waiting worker to activate. Previous unscoped caches are not removed to avoid deleting other apps' caches. Service workers require HTTPS (or localhost); browser eviction and offline behavior vary.
- Existing training features, 74 exercise records, dark theme and GitHub Pages paths retained. No backend, tracking, API keys or account required.

### Verification for v13
Node syntax checks; Chromium mobile emulation with injected HTML and simulated localStorage: malformed backup rejection, valid backup restoration, preservation of corrupt original data, stale snapshot rejection, valid saved data startup, draft validation; five Profile viewport checks. Regression: previous-set copying, preparation sets, notes, undo, timer pause/resume/expiry, history review, coach questions, trends, lighter-day controls, symptom pause; 40 additional viewport checks. No page errors observed. Localhost HTTP navigation was blocked by the test environment (`ERR_BLOCKED_BY_ADMINISTRATOR`); actual browser storage persistence, service-worker install/update/offline behavior, physical devices and public deployment remain unverified. The validator is not a comprehensive security audit and accessibility changes are not a WCAG certification.


## v21.0 — Program Studio

Six goal-specific automatic training tracks: Everyday Athlete, Stronger Foundations, Muscle Building, Aerobic Base, Move With Ease and Sustainable Movement. The Train and Coach screens expose a track selector, with confirmation before changing the underlying profile goal. Existing saved routines, history, journey and current scheduled days are retained; an unfinished workout blocks the change. Switching goals changes future automatic prescriptions. Strength slots are distributed across selected training days to maximize separation where possible. Strength uses longer rests, muscle building can add accessory work, cardio prioritizes easy sustained activity, and mobility prioritizes comfortable movement and balance. Short and lower-recovery sessions retain existing adaptation limits. All tracks remain general exercise guidance, not a clinical or professionally validated individualized prescription. Actual time may differ from estimates. No automatic increase of resistance or maximum testing.

### Verification for v21
Chromium mobile emulation with injected HTML and simulated localStorage: 1,080 varied profile/goal/equipment/time configurations, 1,080 low-recovery adaptation cases, 72 recovery-week comparisons with custom schedules, track switching and backup validation; 15 new viewport checks at 320, 360, 390, 414 and 430px. Four regression suites passed: preflight/resumption/calendar/custom routines, coach and symptom gate, working sets/warmups/notes/timer/undo/history, progression evidence and completed-week statistics. No page errors observed in these checks. Physical-device testing, actual persistent storage, offline installation and public deployment remain unverified. Exercise diagrams remain schematic; no professional anatomical or fitness review has been performed. Cache version 21.0.0. Back up your records before upgrading.


## Version 22 — Photographic reference edition
See PHOTO-README.md and PHOTO-CATALOG.json for coverage and provenance.


## Version 23 — Photographic expansion
15 additional mapped photo references (48/100 total), a combined photo filter, and cache revision 23.0.0. See PHOTO-README.md.

Verification: 100 exercise lesson views, 48 photo references, photo filter and reset, comparison controls and four mobile viewport widths passed Chromium injected-HTML testing with simulated storage. No observed JS runtime errors. Live hosting, cache installation and physical devices are not verified.


## Version 24 — Photographic expansion
Seven additional photographic references (55/100 total), cache revision 24.0.0. All original exercise guides, training features and data schema retained. See PHOTO-README.md.

Verification: Node syntax checks, asset decoding and cache path checks, Chromium injected-HTML testing with simulated storage: 100 exercise lesson views, 55 mapped references, photo filter and reset, comparison controls, homepage and four mobile viewport widths. No observed JS runtime errors. Live hosting, service worker installation, physical devices and professional technique review remain unverified.

## Version 25 — Photographic expansion
Nine additional photographic references (64/100 total), cache revision 25.0.0; fixed hidden-state styling for failed image fallback. All original movement guides, training features and data schema retained. See PHOTO-README.md.

Verification: Chromium with injected HTML, simulated storage and data-URL photo assets: all 100 lesson views, 64-photo filter, movement comparison, welcome and four mobile viewport widths passed without observed page errors. All bundled WebP files decoded successfully. Public hosting, offline service worker and real-device storage remain unverified.

## Version 26 — Photographic expansion
Eight additional photographic references (72/100 total), cache revision 26.0.0. Original movement guides, training features and data schema retained. See PHOTO-README.md.

Verification: Chromium injected-HTML testing using simulated storage and data-URL assets: all 100 exercise lesson views, 72-photo filter, reset, comparison controls, homepage and four mobile widths passed without observed page errors. All 73 bundled WebP images decoded and cache paths checked. Actual hosting, service-worker installation, physical-device storage and professional technique validation remain unverified.


## Version 27 — Photographic Studio
Seven additional exercise photographs (79/100 total), cache revision 27.0.0, and a graceful missing-photo message for exercise lessons. Existing exercise IDs, movement guides, training engine and storage schema are unchanged. See PHOTO-README.md and PHOTO-CATALOG.json.

Verification: Node syntax checks; 80 WebP files decoded; all 86 precache entries verified; Chromium injected-HTML testing with simulated storage and data-URL photos: 100 lessons, 79-photo filter and reset, image failure fallback and four mobile viewport widths passed with no observed JS page errors. Direct browser navigation was blocked by the environment, so public hosting, real storage, service-worker installation and physical-device behavior remain unverified. Professional technique validation remains outstanding.

## v28 verification

JavaScript and service-worker syntax checked with Node. Chromium emulation with simulated storage and embedded image assets checked all 100 lessons, 84-photo filtering, missing-image fallback and four mobile widths (320, 360, 390, 430); no observed runtime errors. All 85 local WebP assets decoded, 91 cache paths checked, ZIP integrity checked. Live service worker, physical devices, professional exercise validation and full training regression testing not verified for this release.

## Version 29 — Violet Studio
Nine additional photographic references (93/100); existing training engine, color system and storage schema unchanged. Cache revision 29.0.0. See PHOTO-README.md.

Verification: Node syntax checks for app JavaScript and service worker, 94 local WebP assets decoded, 100 cache entries checked, and 100 exercise lesson renders (93 photographic references) passed Chromium injected-HTML checks at 390px with simulated storage, with no observed page errors. Direct navigation failed in this environment. Live hosting, offline installation, physical devices, professional technique validation and full training regression testing remain unverified.


## Version 31 — Complete Violet Collection
All 100 exercises have one AI-generated photo reference. Original guides remain. Cache revision 31.0.0.

Verification: Node syntax checks, all 101 WebP files decoded, 107 cache paths checked. Chromium injected-HTML at 390px with simulated storage rendered all 100 lessons with matching photo URLs and no observed JS page errors. Local navigation blocked; actual browser image loading, live hosting, service worker installation, full training regression, real-device testing and professional technique review remain unverified.

## Version 33 — Violet Recovery Center

Recovery Center on Today and Coach, plus universal search. Review today's existing safety check-in, optional sleep duration (0–24 hours), stress (1–5), private notes, and 7/28-day summaries. Missing data is not counted as positive recovery. Journal entries can be edited today or deleted from history; deleting a journal does not remove the training check-in. Repeated lower-recovery days and high reported stress prompt a review, not an automatic training prescription. Existing explicit lighter-day preference and safety rules remain authoritative. Optional studio.wellness33 entries are validated during backup import; prior backups remain compatible. Cache revision 33.0.0.

Verification: Chromium injected HTML with simulated localStorage: journal create/edit via form, check-in return, 7/28-day period and counts, deletion, older backup compatibility and rejection of invalid hours, symptom priority, and four mobile widths (320/360/390/430). Previous endurance interaction suite and all 27 mode/duration combinations rerun successfully, zero observed page errors. All bundled WebP files decoded; cache paths and ZIP integrity checked. Local navigation blocked; actual persistent storage, physical devices, service worker installation, public hosting, professional fitness validation and full strength-training regression remain unverified. No medical readiness score or automatic sleep sensor. Back up before upgrading.

## Version 41 — Violet Training Intelligence

Training-load review is available in Performance, Coach and universal search. Review rolling 7/14/28-day windows, prior equal-length windows, logged workout minutes and separate timed endurance minutes, working resistance sets/holds, rated-session coverage, demanding days and discomfort flags. Workout RPE × minutes uses only valid numeric workout RPE and logged positive duration; separate endurance uses categorical ratings and is not converted to numeric load. Multiple sessions on one day count once toward active and demanding days. Zero activity means no recorded time, not necessarily rest. The last-three-days rule (two demanding days) is a conservative coaching heuristic, not a validated injury-risk threshold. It suppresses otherwise eligible progression advice; no automatic increase, prescription, or physiological readiness score. Existing safety pauses and lighter-week rules take priority. No storage schema changes. All 101 local photos preserved. Cache revision 41.0.0.

Verification: Node syntax checks, Chromium injected HTML with embedded image data and simulated localStorage: exact seeded aggregate comparisons, empty records, 12 new layout checks (3 periods × 4 widths), search, period switching, coach routing, safety precedence and progression candidate → recovery → pause checks. Previous v40 suite rerun (216 plan eligibility/duplicate cases, 27 cardio duration cases, 100 lesson renders, 8 layout checks, six studio shortcuts, image fallback, focus, saved cardio and symptom pause). No observed page errors in tested flows. Real-device, live hosting, storage persistence, offline installation, and independent exercise/fitness review remain unverified. Back up data before replacing files.

## Version 45 — Violet Training Periodization

Optional 12-week journey: entry weeks 1, 5 and 9 cap resistance working sets at two per exercise in automatic and custom workouts. Practice and progress weeks retain normal prescriptions; recovery weeks retain automatic half-rounded-up and custom one-set rules. Daily time, equipment and recovery restrictions still apply. Entry weeks suppress otherwise eligible progression suggestions. Existing routines and logs are not rewritten; saved workout drafts retain their original prescriptions. Workload overview uses pre-adaptation estimates based on today's profile, not historical plan snapshots or required targets. Actual resistance set counts exclude timed movements and future records. No automatic weight increase or storage schema change. Cache revision 45.0.0.

Verification: 648 plan configurations, including 162 entry and 162 recovery week cases; entry-week progression suppression, symptom priority, custom routine cap and preservation, backup validation, eight new mobile layout checks and week detail navigation. Prior 15 progression checks and live calculator flow also passed. Chromium injected HTML and simulated storage; no observed page errors. All bundled WebP files decoded and cache paths checked. No professional validation, live hosting, actual offline installation or physical-device testing. Workload rules are conservative design choices, not independently validated training prescriptions.

