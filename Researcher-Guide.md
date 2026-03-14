# Researcher Guide

**Last Updated:** 2026-03-11 | **For:** Researchers

This page consolidates all researcher-facing documentation: data export, consent/privacy, citation, and experiment routes.

## Start Here

1. **Export study data** - see [Data Export](#data-export) below
2. **Confirm consent/privacy workflow** - see [Consent and Privacy](#consent-and-privacy) below
3. **Cite properly** - see [Citation and Attribution](#citation-and-attribution) below

---

## Data Export

Content owners can download detailed per-trial data in DataShop-compatible format. Instructor Reporting remains the class-focused grading/reporting flow.

**How to download:** Main menu -> Data Download (see [Admin Reference](Admin-Reference#data-download) and [Data Output](Data-Output) for full column reference).

Key points:
- Exported data includes per-trial timing, correctness, response text, and scheduling metadata.
- Fields prefixed with `CF` are custom MoFaCTS extensions to the DataShop format.
- Consult with the project lead (Pavlik) for any new custom field additions.
- Instruction-screen trials output a subset of columns; learning/assessment trials produce the full column set.
- Data Download is restricted to TDFs owned by the current user; admins do not bypass ownership in that flow.
- Condition-root exports can include the selected owned root plus any owned condition branches tied to that root; validate condition labels during QC.

---

## Consent and Privacy

MoFaCTS is an application platform; **institution-specific consent language, IRB protocol, and legal review remain local responsibilities.**

### What MoFaCTS provides

| Concern | MoFaCTS touchpoint | Documentation |
|---------|-------------------|---------------|
| What data is collected | Per-trial logs (response, timing, correctness, scheduling state) | [Data Output](Data-Output) |
| Where data is stored | MongoDB in the deployment environment | [Remote Install](Remote-Install) |
| Access controls | Login authentication; admin/teacher/student roles | [Settings.json Reference](Settings-json-Reference) |
| Data retention | No automatic purge; admin manages backup/deletion | [Admin Reference](Admin-Reference) |

### What you must handle locally

- IRB application and approval
- Informed consent language and procedures
- Data sharing agreements (e.g., if exporting to DataShop or other repositories)
- Participant de-identification beyond what the system provides

---

## Citation and Attribution

### Project link

- Source repository: https://github.com/memphis-iis/mofacts

### How to cite

1. **Software version:** Record the exact version/commit hash used in your study. Include the deployment date.
2. **Learning model literature:** If your study uses or references the adaptive scheduling algorithm, cite the relevant papers from the [Learning Algorithms Reference](Learning-Algorithms-Reference#references).
3. **CITATION.cff:** A machine-readable citation file is available at [`svelte-app/CITATION.cff`](https://github.com/memphis-iis/mofacts/blob/staging/svelte-app/CITATION.cff).
4. **Protocol alignment:** Keep local protocol documents aligned with the exact deployment revision to ensure reproducibility.

---

## Experiment Routes

This section maps experiment-oriented runtime behaviors to their documentation pages.

| Behavior | Where documented |
|----------|-----------------|
| Experiment-oriented login and API-key mode | [Audio & Speech Settings](Audio-and-Speech-Settings) |
| Route context and launch targeting checks | [Experiment Routes](Experiment-Routes) |
| Adaptive unit orchestration (video units) | [Video Sessions](videosession-(video-units-and-adaptive-logic)) |
| Learning unit behavior and scheduling | [Learning Sessions](learningsession-(learning-units)) |
| Assessment/pretest/posttest unit behavior | [Assessment Sessions](assessmentsession-(assessment-units)) |
| Trial type definitions (d, t, s, m, n, i, f) | [Trial Types Reference](Trial-Types-Reference) |
| Content scheduling and algorithms | [Learning Algorithms Reference](Learning-Algorithms-Reference) |

---

## See Also

- [Data Output](Data-Output) - Full column reference for exported data
- [Admin Reference](Admin-Reference) - Admin panel operations
- [Learning Algorithms Reference](Learning-Algorithms-Reference) - Scheduling model details
- [Experiment Routes](Experiment-Routes) - Route and launch context checks
- [Settings.json Reference](Settings-json-Reference) - Runtime configuration
- [Troubleshooting](Troubleshooting) - Issue triage


