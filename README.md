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
