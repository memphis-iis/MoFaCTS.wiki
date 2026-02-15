# Content Creation and Posting

**Last Updated:** 2026-02-15 | **For:** Teachers & Content Creators | **Level:** Intermediate to Advanced

This page is now the routing hub for content authoring docs.

## Start Here

- New authoring workflow: [Quick Start: Content Creation](Quick-Start-Content-Creation)
- Concepts and terminology: [Content Creation Concepts](Content-Creation-Concepts)
- Field-by-field tables: [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- Reusable recipes and examples: [Content Creation Cookbook](Content-Creation-Cookbook)

## Why this split exists

- Concepts explains definitions and mental model.
- Reference Tables is strict field-level lookup.
- Cookbook is task-oriented examples.
- This prevents duplicated snippets and keeps updates focused.

## Navigation

If you were previously sent to this page for TDF field names, use:
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)

If you need practical templates, use:
- [Content Creation Cookbook](Content-Creation-Cookbook)

If you need terminology and boundaries (`deliveryparams` vs `uiSettings`, unit types, etc.), use:
- [Content Creation Concepts](Content-Creation-Concepts)

## See Also

- [Trial Types Reference](Trial-Types-Reference)
- [Stimulus Files](Stimulus-files-(content))
- [Audio and Speech Settings](Audio-and-Speech-Settings)
- [Glossary](Glossary)
- [Troubleshooting](Troubleshooting)
| `displayUserAnswerInFeedback` | "onCorrect" \| "onIncorrect" \| true \| false | "onIncorrect" | Appends the learner's submitted response to the feedback label for the specified outcomes. When combined with simple feedback, the learner answer only shows if another element (such as the centered answer panel) is visible. |
| `displayCorrectAnswerInCenter` | true \| false | false | Moves the correct answer into the dedicated panel between the prompt and response area; helpful when the feedback label itself is kept short. |
| `singleLineFeedback` | true \| false | false | Keeps the feedback label on one line by stripping extra line breaks; set to false when the answer should drop beneath the Correct/Incorrect text. |
| `feedbackDisplayPosition` | "top" \| "middle" \| "bottom" | "middle" | Chooses whether the feedback label renders in the top prompt area, the center overlay, or the lower panel, changing where the Correct/Incorrect text (and any appended answer) appears. |
| `onlyShowSimpleFeedback` | "onCorrect" \| "onIncorrect" \| true \| false | "onCorrect" | Replaces the full feedback sentence with a colorized 'Correct.'/'Incorrect.' label for the selected outcomes; combine with the centered answer panel if you still need the answer visible. |
| `suppressFeedbackDisplay` | true \| false | false | Hides the feedback interface entirely, immediately advancing after an answer. |
| `incorrectColor` | HTML color | "darkorange" | Color used for "Incorrect" labels in feedback. |
| `correctColor` | HTML color | "green" | Color used for "Correct" labels in feedback. |

#### Feedback Interactions
- Turning on `onlyShowSimpleFeedback` keeps the top/bottom label concise; enable `displayCorrectAnswerInCenter` if you still want the full answer visible beneath the prompt.
- `singleLineFeedback` = true keeps the label inline, while false adds a break so the answer text can appear on the next line inside the same container.
- `feedbackDisplayPosition` swaps which DOM container receives the label: top (`UserInteraction`), middle (`feedbackOverride` overlay), or bottom (`userLowerInteraction`).
- `displayUserAnswerInFeedback` appends the learner response unless simple feedback replaces the message; pair it with the centered answer panel when you want both.

---

## See Also

- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Learning Sessions](learningsession-(learning-units))** - Create adaptive learning units
- **[Assessment Sessions](assessmentsession-(assessment-units))** - Create tests and quizzes
- **[Video Sessions](videosession-(video-units-and-adaptive-logic))** - Create video units with adaptive questions
- **[Stimulus Files](Stimulus-files-(content))** - Question content and media
- **[Trial Types Reference](Trial-Types-Reference)** - Understanding d, t, s, m, n, i, f trial types
- **[Audio & Speech Settings](Audio-and-Speech-Settings)** - Configure speech recognition and text-to-speech
- **[Settings.json Reference](Settings-json-Reference)** - Runtime configuration reference
- **[Troubleshooting](Troubleshooting)** - Canonical issue triage
- **[Glossary](Glossary)** - Canonical terminology and scope definitions
- **[Data Output](Data-Output)** - Analyze student performance
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).

