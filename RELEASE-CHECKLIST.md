# FITFORM v119 — Release acceptance checklist

## Inherited v117 checks (rerun before release)
- [x] 290 exercise guides with visual references; one explicitly shared starting-position image.
- [x] All prior image assets and catalog records preserved.
- [x] Catalog / backlog / file / cache inventory audit and simulated service worker.
- [x] All 12 executed non-network test suites passed, including startup, workout generation, lesson rendering, training flows, coach, data storage simulation and mobile layout checks.
- [x] JavaScript syntax checks.

## On your actual GitHub Pages URL and iPhone
- [ ] Export a backup from the current app before replacing files. Keep the same URL/origin.
- [ ] Publish the archive contents, open the live HTTPS URL, confirm version 119.0 and complete the GitHub Actions checks.
- [ ] In Safari, open several exercises and verify their photos and written instructions; install via Share > Add to Home Screen, then launch from its icon.
- [ ] Generate a workout; log sets/reps, use rest timer, finish session, verify history, close/reopen and verify records remain.
- [ ] While connected, use App & device status > Check offline files. Once the offline worker is active, enable airplane mode and verify relaunch, exercise photos and a test workout. Reconnect and verify history. Avoid deleting actual user records during testing.
- [ ] Export a backup and test restoration using a separate test profile/device if possible.
- [ ] Have a qualified exercise professional review the photographic and written technique guides, especially equipment and band setup. The shared ID 225 reference is a starting position only.

Actual HTTP/offline test could not run here: Chromium blocked local-network navigation. Physical device and live deployment checks have not been performed. The final package is not a production-readiness certification.
