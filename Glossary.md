# Glossary

**Last Updated:** 2026-02-15 | **For:** Students, Teachers, Admins, Developers

This page is the canonical source for wiki terminology.

## Core Content Terms

| Term | Canonical Definition |
|---|---|
| Lesson | The learner-facing content item shown on the dashboard. In authoring/upload terms, a lesson is the uploaded **TDF package** (TDF + stimulus file + optional assets such as images/audio/video). |
| TDF | Training/Tutor Definition File. JSON configuration that defines lesson structure and behavior (`setspec`, `units`, `deliveryparams`, etc.). |
| TDF package | The ZIP upload bundle containing at minimum a TDF and its referenced stimulus file, plus optional assets. |
| Content module | **Legacy synonym** for lesson/TDF package in some admin UI and older docs. Canonical term is **lesson**. |
| Root TDF | The primary TDF entry for a lesson that can include randomized condition variants (sub-TDFs). |
| Sub-TDF | A condition variant under a root TDF, typically tracked for assignment/counts rather than shown as a separate lesson. |

## Stimulus Terms

| Term | Canonical Definition |
|---|---|
| Stimulus file | JSON content file referenced by `setspec.stimulusfile`; stores the instructional items/questions and answer data. |
| Cluster | A group of one or more related stimuli (`stims`) in the stimulus file. Many scheduling rules select at the cluster level (for example `clusterlist`). |
| Stim / stims | A single stimulus entry (`stim`) or the array of stimulus entries (`stims`) inside a cluster. A stim contains fields like `display` and `response`. |
| Schedule | The generated per-student sequence of assessment trials produced from an `assessmentsession` template. |
| Group template | In assessment sessions, the `conditiontemplatesbygroup` pattern that defines how clusters repeat and are positioned. |
| Unit template | A reusable unit definition stored in `setspec.unitTemplate`, commonly used by adaptive video logic. |

## Settings Scope Terms

| Term | Canonical Definition |
|---|---|
| `deliveryparams` | Timing, sequencing, scoring, and behavior controls for a unit's trial delivery (for example `drill`, `correctprompt`, `reviewstudy`, spelling/phonetic matching). |
| `uiSettings` | Presentation-only controls for UI layout/text/visibility (for example timer display mode, button labels, prompt positioning/colors). |
| `d(x, y)` | Data-export helper notation meaning: use `x` if present; otherwise use fallback `y`. |

## Audio/API Flow Terms

| Term | Canonical Definition |
|---|---|
| Embedded API keys | Lesson-embedded `speechAPIKey` / `textToSpeechAPIKey` from TDF `setspec`; used directly when route/config enables embedded-key mode. |
| Profile flow | Standard logged-in learner flow where speech recognition normally uses the learner profile key (`Meteor.user().speechAPIKey`) unless embedded-key mode is enabled. |
| Experiment logins | Login/entry routes that enable embedded-key mode (`useEmbeddedAPIKeys = true`) so lesson-embedded keys are used directly. |

## Related Pages

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Content Creation and Posting](Content-Creation-and-Posting)
- [Stimulus Files (Content)](Stimulus-files-(content))
- [Audio & Speech Settings](Audio-and-Speech-Settings)
- [Student Overview](Student-Overview)
