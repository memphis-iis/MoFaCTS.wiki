# H5P Trial Displays

> **Historical reference only.** H5P authoring, package upload, playback, and trial runtime are no longer supported. Existing H5P database records, stored files, and learner-history envelopes are not deleted or migrated; historical learner records remain readable and exportable. New content containing `display.h5p` is rejected explicitly.

**Last Updated:** 2026-05-27 | **For:** Teachers, content authors, experimenters, and researchers | **Level:** Advanced

Audience: Advanced authors and researchers. H5P is a trial display and interaction contract, not a separate MoFaCTS session type.

## Overview

H5P trial displays let a stimulus render an H5P activity through `display.h5p`. The surrounding unit can still be a [Learning Session](learningsession-(learning-units)) or [Assessment Session](assessmentsession-(assessment-units)); H5P owns the learner interaction for that trial.

Use H5P when you need:

- an interactive activity such as multiple choice, fill-in-the-blanks, drag-and-drop, drag-the-words, or true/false
- H5P runtime events and scores to be normalized into MoFaCTS history
- one H5P activity to produce one or more model/history observations

Do not model H5P as a new unit type. It is a `display.h5p` object inside a stimulus.

## Authoring Shape

H5P appears in the stimulus file:

```json
{
  "display": {
    "text": "H5P learning activity: Multiple Choice.",
    "h5p": {
      "sourceType": "self-hosted",
      "contentId": "h5p-tester-multichoice-001",
      "packageAssetId": "multiple-choice-713.h5p",
      "library": "H5P.MultiChoice 1.16",
      "completionPolicy": "xapi-completed",
      "scorePolicy": "record-only",
      "preferredHeight": 420
    }
  }
}
```

For learning sessions, include `h5p` in the display field subsets when the H5P activity should appear:

```json
{
  "deliverySettings": {
    "drillFields": "h5p,text",
    "reviewFields": "h5p,text",
    "studyFields": "h5p,text"
  }
}
```

## Display Fields

| Field | Required? | Meaning |
|---|---:|---|
| `sourceType` | yes | `external-embed` or `self-hosted`. |
| `completionPolicy` | yes | `viewed`, `manual-continue`, `xapi-completed`, or `xapi-passed`. |
| `embedUrl` | external only | HTTPS or same-origin relative URL for external embeds. |
| `contentId` | self-hosted only | Stable H5P content identifier. |
| `packageAssetId` | self-hosted only | `.h5p` package asset included with the content package. |
| `library` | self-hosted only | H5P library metadata such as `H5P.MultiChoice 1.16`. |
| `scorePolicy` | self-hosted only | `record-only`, `correct-if-passed`, or `correct-if-full-score`. |
| `preferredHeight` | no | Positive number; runtime clamps rendered height into supported bounds. |

External embeds are display-oriented and support `completionPolicy` values `viewed` and `manual-continue`. Self-hosted H5P requires `contentId`, `packageAssetId`, `library`, an xAPI completion policy, and a supported score policy.

## Assessment Templates

H5P-owned assessment trials use `h` markers in schedule templates. Current H5P tester content uses:

```text
0,h,h,0
```

Meaning:

- first `0`: stimulus offset within the selected cluster
- second `h`: H5P owns the interaction surface
- third `h`: H5P-defined event/result rather than a native text or button response
- fourth `0`: schedule location offset

## Runtime and History Behavior

The H5P trial-display adapter registers the `h5p` display type and validates required media/history capabilities. Runtime behavior is intentionally strict:

- invalid `display.h5p` objects stop with a clear error
- self-hosted H5P trials require an H5P result before history is written
- H5P result `contentId` must match the current display
- H5P history rows use `eventType: "h5p"` and `typeOfResponse: "h5p"`
- summary data and part-level event data are written under the `h5p` history extension field

When H5P emits part-level correctness, each part can count as a model/history observation for the same card. If part events are unavailable, integer `score` and `maxScore` can be expanded into observations. If correctness is indeterminate, model outcome resolution fails clearly.

## Data and Research Notes

Researchers should inspect exported H5P rows for `eventType`, `h5p.contentId`, `h5p.eventType`, `h5p.eventIndex`, `h5p.correct`, `h5p.response`, and timing fields. Multi-part widgets such as drag-and-drop can produce ordered part rows in addition to the base trial summary.

For exports and privacy planning, see:

- [Data Output](Data-Output)
- [Data Privacy, IRB, and FERPA Notes](Data-Privacy-IRB-FERPA-Notes)

## Operational Validation

1. Confirm the `.h5p` packages are included in the uploaded content package.
2. Confirm each H5P stimulus has a stable `contentId`.
3. Confirm `drillFields`, `reviewFields`, or `studyFields` include `h5p` for learning-session display.
4. For assessment use, confirm schedule templates mark H5P-owned trials.
5. Run one complete activity and confirm H5P rows appear in Data Output.

## See Also

- [Stimulus Files](Stimulus-files-(content))
- [Trial Types Reference](Trial-Types-Reference)
- [Learning Sessions](learningsession-(learning-units))
- [Assessment Sessions](assessmentsession-(assessment-units))
- [Developer Reference Guide](Developer-Reference-Guide)
