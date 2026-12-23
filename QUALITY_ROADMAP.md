# Pro / pro.try4ever.com — Production Quality Roadmap

This file is the handoff contract for the next contributor. The website is a local-first single-page app; changes must preserve offline use, safe text rendering, and round-trip data portability.

## Completed in this pass

- [x] Bound workout and exercise-library JSON imports to 10 MB, reject excessive nesting, and reject prototype-pollution keys (`__proto__`, `prototype`, `constructor`).
- [x] Validate imported exercise records before merging them into the library.
- [x] Escape CSV cells and neutralize spreadsheet formula starters (`=`, `+`, `-`, `@`).
- [x] Reject negative, non-finite, and out-of-range 1RM inputs.
- [x] Treat `0` as bodyweight for bodyweight movements when a current bodyweight is available; explain the missing-weight case instead of silently recording a zero 1RM.

## P0 verification before deployment

- [ ] Run malformed JSON, 10 MB boundary, duplicate IDs, partial schema, and `__proto__` import cases in a real browser.
- [ ] Verify a 50-workout history prints across pages and exports/imports with byte-level field fidelity.
- [ ] Verify a 0-lb × 15-rep push-up/pull-up test uses Settings bodyweight, while a 0-lb barbell test is rejected.
- [ ] Verify rapid Generate clicks produce one routine and replacement confirmation preserves the paused workout unless explicitly discarded.
- [ ] Verify empty exercise pools show a recoverable message and never leave a spinner running.
- [ ] Verify custom names and shared URLs render as text, never executable HTML.

## P1 product parity backlog

- [ ] Port the Android/iOS authored-coach source/provenance model to the web for each exercise family.
- [ ] Add equipment-profile presets, kg/lb switching, targeted grip/foot warm-up mode, and workout comparison.
- [ ] Add monthly backup reminders and an export-health indicator.
- [ ] Add component-radar explanations and plain-English readiness breakdowns.
- [ ] Add focused Playwright scenarios for mobile Safari, Android back gestures, private browsing, offline/PWA cold start, 200% text, and screen-reader modal focus.

## Release checklist

- [ ] `git diff --check` is clean.
- [ ] Browser smoke suite passes on desktop Chromium, iOS Safari, and Android Chrome.
- [ ] No credentials, personal data, or generated build artifacts are committed.
- [ ] Deploy, open the live site, complete one onboarding-to-logged-set flow, and record the URL/date in the release note.
