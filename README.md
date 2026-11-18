# Swiss Naturalization Study App

A French-language, browser-based study aid with Geneva/Troinex-oriented content. This is not an official naturalization service or a validated examination simulator. Its encouragement messages and scores do not establish readiness or eligibility.

## Implemented scope

- 141 multiple-choice questions across nine themes, explanations and theme statistics.
- Weighted revision prioritizing unseen questions, then questions with higher adaptive error weights.
- A 20-question practice session with summary and weak-theme feedback.
- 28 interview prompts in seven categories, with reading/training views and self-marked mastery.
- Progress in browser localStorage; no implemented account, backend or cross-device sync.

React 19, TypeScript, Vite 8, Tailwind CSS, Framer Motion and Lucide icons. Package version is currently `0.0.0`; `private: true` prevents normal npm publication, not public web hosting.

## Local development

Use a Node release supported by the locked Vite version. The documented verification used Node 26.13.1; this repository does not currently pin a runtime or supply CI coverage.

```sh
npm ci
npm run dev -- --host 127.0.0.1
npm run build
npm run lint
npm run preview -- --host 127.0.0.1
```

Development and preview commands keep running until stopped. Preview serves the generated build and is not a production hosting solution. There is no `npm test` script.

## Documentation

- [Architecture and trust boundaries](docs/architecture-hld.md)
- [Implementation and rule traceability](docs/architecture-lld.md)
- [Operations and content maintenance](docs/operations.md)
- [Verification and remaining gaps](docs/verification-2026-11-18.md)

`CLAUDE.md` retains the original project brief. Its React 18, JSX layout, question-count and deadline assumptions are historical, not the current implementation contract. Question facts, particularly current affairs and legal explanations, require independent official-source review before reliance.

Interview answers are prewritten first-person examples, not verified personal facts. Adapt them truthfully to your own experience.
