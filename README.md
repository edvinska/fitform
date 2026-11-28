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
