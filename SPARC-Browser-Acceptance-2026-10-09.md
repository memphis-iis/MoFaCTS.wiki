# SPARC browser acceptance — October 9, 2026

**Result: partial acceptance.** Both selection cycles ran with real provider responses in the localhost hotfix application. All five instructional primitives were observed in both versions, including the different stopping behavior. Two observed problems and the untested cases below prevent a blanket acceptance claim.

## Environment and scope

- Native hotfix watcher at `http://localhost:3200`; in-app Chromium browser; existing local administrator account; synthetic answers only.
- Uploaded the unchanged Student Selected and Agent Selected Confidence Interval TDF/stimulus pairs from the existing config repository through the application's upload UI. Import-as-copy and email were unchecked. The original Confidence Interval package was not changed.
- Real provider generation and scoring used the authored `openai/gpt-5.4-nano` model, confirmed in the provider response. No substituted provider output or hidden score/state injection was used.
- This walkthrough changed local lesson/test history data and this acceptance documentation. It did not edit application code, migrate data, deploy, commit, or push. Existing application, wiki, and config working-tree changes were preserved.
- Local screenshots and upload archives are ignored under `C:\dev\MoFaCTS\tmp\sparc-browser-acceptance`. They are local evidence, not published wiki assets.

## Student-selected version

| Check | Observed result |
| --- | --- |
| Opening and initial response | Standard opening displayed; keyboard entry, Tab to Submit, and Enter submitted the answer. One scored turn produced the six-option menu. |
| Menu/input boundary | Response field became read-only and Submit disabled while choosing. Focus moved to the first option. |
| Early progression | Move to the next target worked before full coverage; it returned another menu without adding a learner turn. |
| Question only | Generated one question; input regained focus. Reload restored the same question once. Answering returned directly to the menu. |
| Explanation and question | Explanation preceded one question. |
| Rich content and question | First request failed validation, as described below. Explicit retry produced a readable table/worked interpretation followed by one question. |
| Explanation, rich content, question | Explanation, table, and final question appeared in the required order. |
| AutoTutor response | Native acknowledgement and targeted elicitation appeared as one coherent response; no extra generic question was appended. |
| Fully covered practice | Coverage reached 3/3 at turn 3. Further selections and answers continued through turn 6, and the menu remained available. |
| Save/resume | Save and return reached Practice. Continue reopened 3/3 coverage, six turns, and all six menu options, without another assessment. |

## Agent-selected version

| Synthetic response sequence | Observed production/output |
| --- | --- |
| Initial incorrect interpretation about individual people | Misconception start; native AutoTutor prompt and correction. |
| No-progress answer | `dialogue.scaffold.misconception.prompt-no-progress`; `instruction.explanation-question`. |
| Another no-progress answer | `dialogue.scaffold.misconception.hint-no-progress`; `instruction.rich-question`, rendered as a table and question. |
| Another no-progress answer | `dialogue.scaffold.misconception.assertion`; `instruction.explanation-rich-question`, with correct component order. |
| Corrected misconception | Misconception score returned to zero; an expectation-start production selected a pump. |
| Two subsequent uncertain answers | An expectation pump-progress response, then `dialogue.scaffold.expectation.pump-no-progress` invoking `instruction.question`. The first uncertainty response coincided with a coverage increase; this walkthrough did not audit cumulative AI scoring. |
| Full correct interpretation | 3/3 expectations and eight turns. No new question or agency menu; response input and Submit disappeared and Continue became available. |
| Reload and finish | Reload restored 3/3 and eight turns with Continue. Continue returned to Practice. |

No agency choice buttons were shown during the agent sequence. Both versions exercised the shared five-primitive catalog through their respective productions.

## Observed problems

1. **Generated rich content was rejected once.** Selecting Example or visual and a question produced `Invalid rich instruction: Unsupported rich instruction element`. The failed raw output was not captured, so the offending tag is unknown. The app retained the accepted choice, disabled the other choices, and enabled an explicit retry of the same choice. Reload retained that binding; retry succeeded without another scored turn. This demonstrates recovery, but the initial generation was a real learner-visible failure. The provider prompt requests semantic HTML, while validation imposes a tag allowlist that is not enumerated in that prompt. Align the generation contract with the renderer's existing supported HTML and improve diagnostic specificity; do not weaken sanitization or substitute content.
2. **Answer inputs have no accessible name.** Both versions expose an unnamed textbox in the accessibility tree. The `text-input`/`fraction-input` branch in `mofacts/client/views/experiment/svelte/components/SparcNode.svelte` does not associate the authored response label with the input. Keyboard focus and submission worked, but this does not satisfy accessible labeling.

Generated question relevance also warrants human review: several prompts revisited long-run coverage while the diagnostic selected-target identifier ended in `e3`. No target-binding defect or scoring regression was established by this observation, and no provider/scoring changes were made.

## Still unverified

- Competing different choices against one menu in live Mongo: a second browser login invalidated the first session before both selections could reach arbitration. Session invalidation is not evidence of choice conflict handling. No authentication bypass was used.
- Deliberate double-submit, stale/tampered choice, and uncertain-history-write injection in a live browser. Existing automated contracts remain separate evidence.
- Feedback-bearing drill-node continuation into the next menu. These composite questions exercised the test-only path; native AutoTutor feedback is a different case.
- Image/figure asset rendering. The reference lessons supplied no image assets and generated tables/worked interpretations; this does not cover every supported rich form.
- Original AutoTutor reference lesson before/after comparison, a non-admin learner account, narrow/mobile layouts, full screen-reader announcements, and non-English localization.
- Direct numerical inspection of persisted logit deltas and live/hydrated passive probabilities. Browser progress is not evidence of this internal numerical contract.

## Relation to earlier verification

The previously authorized Meteor integration run passed: harness 16, server 777 (15 pending), Chromium client 1,095 (7 pending), with zero server/client failures and exit code 0. Full typecheck, lint, the 165-test isolated SPARC suite, and 27 analytics-method tests had passed before this walkthrough. Those checks were not rerun: no application code changed, and authorization for another `test:ci` invocation was not available. Wiki diff/whitespace checks were performed for this documentation update.

Resolve the rich-output contract and input-label findings, then recheck those browser paths. Keep the remaining cases open until separately exercised; this run supports the core cycle behavior, not complete release or learner-study readiness.
