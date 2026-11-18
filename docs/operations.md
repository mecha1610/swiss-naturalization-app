# Operations and content maintenance

## Safe checks

From the repository root, `npm ci`, `npm run build` and `npm run lint` reproduce dependency installation, type/bundle checks and lint. Installation may execute dependency scripts subject to local npm policy. Do not relax that policy merely to reproduce a check. Build writes `dist`; it neither publishes nor updates a website. `npm run preview -- --host 127.0.0.1` is a local manual check, not a production server.

No automated test command or CI workflow is provided at this baseline. Recommended future suites: weighted selection and bounds, malformed persisted JSON shapes, storage failures, reset scope, exam uniqueness and short pools, interaction/accessibility and reload behavior.

## Browser troubleshooting and data handling

- Progress lost after restart: check origin, browser profile, private mode and site-data policies. Writes are silently best-effort; successful UI interactions do not prove persistence.
- Corrupt progress: inspect the three documented localStorage keys. Clearing site data loses progress; obtain user approval and preserve a copy first if needed. There is no built-in import/export or restore validator.
- Home reset does not reset interview mastery.
- Assets fail after hosting: verify the built base URL matches the serving path. Do not infer deployment from a successful build or the GitHub Actions environment flag.

A browser-local JSON copy is not a tested recovery plan. Do not add credentials, personal interview answers or sensitive user details to bundled JSON, source or logs; all bundled content is accessible to visitors.

## Content change workflow

1. Identify affected question IDs/themes and preserve stable IDs when meaning stays the same.
2. Verify each factual claim against an appropriate authoritative source. Record URL, checked date, jurisdiction and reviewer in a maintained content ledger; this ledger is a proposed requirement, not implemented infrastructure.
3. Validate unique IDs, declared choices, correct indices and theme membership. Independently review ambiguous wording and explanations.
4. Run build and lint, then exercise the affected quiz/interview views. Check whether existing local progress remains meaningful.
5. Record unresolved content questions and review dates before a separately approved release.

Current affairs require recurring review; the original brief's dates are not evidence of current legal validity. The practice threshold is not an official pass mark. Do not market a result as eligibility advice or guaranteed examination readiness.

When changing question counts, reconcile `THEMES[].total` with the JSON counts because theme statistics use that static denominator.
