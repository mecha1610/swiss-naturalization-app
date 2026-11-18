# Low-level design and business-rule traceability

Baseline: `b5fd296`. Rules below describe code, not an approved educational protocol. No automated behavioral tests exist in this baseline.

| Rule / contract | Implementation evidence | Verification gap |
|---|---|---|
| Home, quiz, exam and interview screens | `src/App.tsx` | Navigation/UI acceptance |
| Questions identify theme, difficulty, option count and correct index | `src/types.ts`, `src/data/questions.json` | Runtime schema validation absent |
| Unseen questions are selected before seen questions | `src/hooks/useSpacedRepetition.ts`, `pickWeighted` | Seeded statistical/selection tests |
| Default weight 1; correct multiplies by 0.6 with floor 0.2; incorrect multiplies by 3 with ceiling 5 | same hook, `updateWeight` | Boundary tests |
| Review count is weight >1.5, not an elapsed-time schedule | same hook, `getDueCount` | Threshold tests |
| History increments answered and correct counts | same hook | Reload/failure tests |
| A quiz choice is accepted once before next | `src/components/QuizScreen.tsx` | Interaction tests |
| Exam selects up to 20 distinct questions at mount | `src/components/ExamMode.tsx` | Short-pool and duplicate tests |
| Exam encouragement switches at 14 correct; weak theme means <50% correct | same component | Educational validation absent |
| Interview answer reveal and self-marked mastery | `src/components/EntretienScreen.tsx` | Reload and mode-switch tests |

## Persistence

`nq_weights`: object keyed by question ID with numeric weights.
`nq_history`: object keyed by ID with `{answered, correct}` counters.
`nq_mastery`: separate object keyed by interview item ID with boolean values.

The hook initializes from JSON and writes weights/history separately on answers. There is no transaction, migration, schema version, cross-tab conflict management or storage-error notification. Home reset calls `resetWeights`, removes only weights/history and resets those in-memory values. It does not clear interview mastery. Changing question IDs can orphan or incorrectly associate stored progress.

## Session behavior

Quiz selection can repeat after the unseen pool is exhausted. Exam selection is intentionally fixed for the component lifetime; later answer weights affect future selection, not the current exam set. Answering updates shared history immediately, even before finishing the exam. A reload does not restore the in-progress exam. Empty pools have guards; an exam with fewer than 20 available questions still uses a displayed denominator of 20 and the threshold 14, so dataset reductions need dedicated validation.

The name “spaced repetition” denotes adaptive weighting here, not SM-2 or calendar-based scheduling. No timers or next-review dates exist.

## Static dataset checks

Inspection found 141 unique question IDs across nine themes, with options matching declared choice counts and valid correct-answer indices. Interview content contains seven categories and 28 prompts. These structural checks do not validate explanations, correctness, freshness or official provenance.

## Metric interpretation

Home “Correctes” counts questions with at least one historical correct answer, not current mastery. Interview mastery counts all truthy stored entries, including stale IDs; changes to the content can leave orphaned progress and overstate the displayed count. Interview answers are static first-person examples, not verified facts about a user.

The overall success rate uses all attempts. Some global counters retain orphaned stored IDs. `THEMES[].total` is a static denominator, separate from the question JSON, and must stay synchronized with dataset changes.
