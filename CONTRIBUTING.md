# Contributing to ARA 2697 — Earth Cartographer

Thanks for helping the Earth Cartographer (Climates theme) get better.

## Ground rules
- **Local-first:** single `index.html`, no account, no tracking, no required network calls. No analytics/remote fonts/third-party scripts.
- **i18n parity:** every string in EN, PT-BR and ES, same meaning/placeholders. Update three READMEs together; keep `docs/guide.md` trilingual.
- **Specific, real content:** latitude belts, currents, rain shadows and Köppen examples must be geographically accurate.
- **Accessibility:** labels, focus, contrast intact.

## Development
1. Clone, open `index.html` — no build.
2. Small focused commits.
3. Run `node tests/run.mjs` before committing; all checks pass, extend tests for new features.
4. Verify EN/PT/ES manually.

## Pull requests
What/why (EN/PT/ES), mention test output, one topic per PR.

## Issues
Inputs (latitude, altitude, current, barrier), language, browser, expected. No personal location history.
