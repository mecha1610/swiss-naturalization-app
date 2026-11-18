# High-level design

Baseline: `b5fd296`; documentation inspection: 2026-11-18.

## Components and flows

`main.tsx` mounts React; `App.tsx` selects home, quiz, exam or interview screens using component state rather than URL routes. Static JSON is bundled at build time. Theme selection feeds the quiz pool; a shared `useSpacedRepetition` hook provides history, weights and selection. Interview mastery is separate component-managed persistence.

```text
Bundled question/interview JSON -> React screens -> answer / self-assessment
                                      |                   |
                                      +-- hook/state <----+
                                               |
                                     browser localStorage
```

There is no implemented server API, authentication, database server, agent or external inference service. No fetch calls were found in application source during this inspection. This is a source observation, not a browser network/privacy certification: the static hosting provider and dependencies remain separate trust boundaries.

## Dependencies and delivery

React/React DOM render the interface; Framer Motion supplies animations; Lucide supplies icons. Vite bundles, TypeScript checks code, Tailwind styles it, ESLint checks configured rules. Static files in `dist` are the build deliverable. Vite's base is `/swiss-naturalization-app/` when `GITHUB_ACTIONS` is set, otherwise `/`. A host using another subpath must reconcile that build-time assumption. No deployment workflow exists at this baseline; generating a build does not deploy it.

## Data and trust

Question JSON is asserted as TypeScript types, not runtime-validated. Browser persistence is untrusted input: loaders catch JSON syntax/access errors but do not validate parsed shapes. Same-origin scripts can read progress. Storage is not encrypted, synchronized or guaranteed durable. An unavailable or full store is silently tolerated, so a session can work in memory without surviving reload.

Revision history and interview mastery use different keys and reset behavior. Users should not be promised that the home reset removes all app data. No service worker/offline guarantee or content provenance checking is implemented.

## Scope limits

This study prototype needs automated behavioral tests, content provenance and freshness review, accessibility/mobile acceptance, runtime pinning and a deployment/security policy before an enterprise-readiness claim. Educational score thresholds are application heuristics, not official assessment criteria. The app's local content focus is not a guarantee of coverage for another municipality.
