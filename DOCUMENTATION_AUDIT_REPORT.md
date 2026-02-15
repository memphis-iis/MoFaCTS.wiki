# MoFaCTS Wiki Documentation Audit Report

**Audit Date:** 2026-02-15  
**Auditor Role:** Senior Technical Editor / UX Documentation Specialist / Software Quality Auditor  
**Scope:** All 40 pages in `mofacts.wiki`  
**System Version:** Meteor 3.4+ (`svelte-app` canonical deployment)

---

## Executive Summary

### Overall Strengths

1. **Clear information architecture exists.** The wiki has a role-based Home page, a functional sidebar, and a Documentation Scope and Policy page that establishes source-of-truth rules. This is better than most open-source projects.
2. **Strong onboarding funnel for teachers.** The Teacher-First-Hour → Quick-Start-Content-Creation → Class-Setup-and-Assignment-Workflow chain is well-sequenced and avoids unnecessary depth.
3. **Glossary and terminology discipline.** A canonical Glossary exists and several pages cross-reference it. The `deliveryparams` vs `uiSettings` boundary is clearly drawn.
4. **Troubleshooting page is well-structured.** The symptom → cause → fix decision tree with deployment-branch awareness is excellent and avoids the common anti-pattern of mixing dev/prod advice.
5. **Content authoring split (Concepts / Reference Tables / Cookbook) is a sound architecture** in principle—it separates "why" from "what" from "how."

### Major Weaknesses

1. **Duplicated reference tables.** The Content-Creation-and-Posting "routing hub" page contains a full copy of the Feedback & Review uiSettings table that also lives in Content-Creation-Reference-Tables, directly violating its own stated purpose.
2. **Bloated, near-identical "See Also" sections.** Most pages carry 8–14 See Also links that are largely the same set, creating visual noise and maintenance burden without aiding navigation.
3. **Stale dates and legacy formatting.** Six pages still show "Last Updated: 2025-01-12" while the rest show "2026-02-15." Assessment Sessions still uses XML tag notation (`<clustersrepeated>`) for a JSON-formatted system.
4. **No visual aids anywhere.** Zero screenshots, diagrams, or annotated UI images across 40 pages. This is a critical gap for a system with significant UI-driven workflows.
5. **Researcher documentation is skeletal.** Three pages (Researcher-Overview, Consent-and-Privacy, Citation-and-Attribution) are stubs with essentially no substantive content.

### Top 5 Priority Fixes

| # | Fix | Impact | Effort |
|---|-----|--------|--------|
| 1 | Remove duplicated uiSettings tables from Content-Creation-and-Posting; keep only in Reference Tables | Eliminates the single largest redundancy and confusion about which page is canonical | Low |
| 2 | Standardize See Also sections to ≤5 links per page, role-relevant only | Reduces noise on every page; simplifies maintenance | Medium |
| 3 | Update 6 stale page dates; remove XML tag notation from Assessment Sessions | Fixes correctness issues that erode trust | Low |
| 4 | Add annotated screenshots for the 4 core workflows (upload, assign, practice, export) | Largest single usability improvement possible | Medium |
| 5 | Consolidate or substantively expand the 3 researcher stub pages | Closes the biggest audience gap | Medium |

---

## Redundancy Report

### 1. Duplicated uiSettings Feedback Tables

**Location A:** [Content-Creation-Reference-Tables.md](Content-Creation-Reference-Tables.md) — "Feedback & Review Interface" table + "Feedback Interactions" section (lines ~155–195).  
**Location B:** [Content-Creation-and-Posting.md](Content-Creation-and-Posting.md) — identical table block appended after the "routing hub" navigation section.

**Evidence:** Both contain the identical `displayUserAnswerInFeedback`, `displayCorrectAnswerInCenter`, `singleLineFeedback`, `feedbackDisplayPosition`, `onlyShowSimpleFeedback`, `suppressFeedbackDisplay`, `incorrectColor`, `correctColor` table rows and the identical four-bullet "Feedback Interactions" explanation.

**Impact:** A reader following links from the hub to the Reference Tables sees the same content twice. Worse, Content-Creation-and-Posting declares itself a "routing hub" that should not contain reference content, then contradicts that declaration.

**Fix:** Delete the entire uiSettings block (tables + Feedback Interactions) from Content-Creation-and-Posting. The last valid section should be the "Navigation" block. Keep the tables exclusively in Content-Creation-Reference-Tables.

### 2. Bloated See Also Sections

**Scope:** 25+ pages carry See Also blocks of 8–14 links. The following link set appears in approximately 15 pages nearly verbatim:

```
Quick Start, Content Creation Overview, Learning Sessions, Assessment Sessions,
Stimulus Files, Trial Types, Audio & Speech, Settings.json, Troubleshooting, FAQ, Glossary
```

**Examples of near-identical blocks:**
- Content-Creation-Reference-Tables: 14 links
- Audio-and-Speech-Settings: 9 links
- Trial-Types-Reference: 7 links
- Learning Sessions: 11 links
- Assessment Sessions: 10 links

**Impact:** The See Also sections become invisible through repetition. A user on the Assessment Sessions page does not need a link to Quick Start; they are far past that stage.

**Fix:** Cap See Also at 5 links per page. Select only links that are (a) the logical next/previous page for the reader's workflow, or (b) a genuinely related reference not already linked in the body text. Remove "Questions? Check the FAQ" boilerplate footer from all pages—it is already in the sidebar.

### 3. Quick-Start-Content-Creation Duplicates Reference Tables Content

**Overlap:** The Quick Start page includes a `setspec` field table (6 rows), a delivery parameters table (4 rows), and stimulus file structure examples that overlap significantly with Content-Creation-Reference-Tables.

**Assessment:** This is *partially justified*—a quick start should be self-contained. However, the setspec table and the delivery params table are simplified subsets presented without marking them as such, which risks readers treating the Quick Start as the complete reference.

**Fix:** Keep the Quick Start tables but add a note above each: "Subset of most common fields. For the complete reference, see [Content Creation Reference Tables](Content-Creation-Reference-Tables)." This preserves self-containment while preventing misuse as a complete reference.

### 4. Repeated "What Is MoFaCTS?" Definitions

**Locations:**
- Home.md: one-sentence definition
- FAQ.md: "What is MoFaCTS?" answer
- Student-Overview.md: "What is the MoFaCTS system?" paragraph
- Cost Analysis: introduction paragraph

These are not identical but cover the same ground with varying detail.

**Fix:** Keep the Student-Overview expanded version (it's the best). Keep the Home one-liner. In FAQ, replace the answer with: "See [Home](Home) for a summary or [Student Overview](Student-Overview) for details." Remove the definition from Cost Analysis (it's unnecessary in a cost document).

### 5. Terminology Notes Repeated

The note "some admin pages call lessons 'content modules'—they are the same learner-facing item" appears in:
- Student-Overview.md
- Quick-Start-Content-Creation.md

Both correctly point to the Glossary.

**Fix:** Keep in Student-Overview (student-facing context). Remove from Quick Start (teacher audience already gets this from Glossary and Content-Creation-Concepts).

### 6. calculateProbability Functions Overlap

The Learning Sessions page documents `pFunc.logitdec`, `pFunc.recency`, `pFunc.arrSum`, `pFunc.errlist`, etc.  
The Learning Algorithms Reference page also documents the default probability model using these same functions.

**Fix:** Keep the mathematical/conceptual explanation in Learning-Algorithms-Reference. In Learning Sessions, keep only the table of `p.*` variables and link to Learning-Algorithms-Reference for function definitions. This eliminates ~60 lines of duplication.

### Proposed Consolidation Plan

| Redundancy | Action | Pages Affected |
|---|---|---|
| uiSettings tables in hub page | Delete from Content-Creation-and-Posting | 1 page |
| See Also bloat | Trim to ≤5 per page | ~25 pages |
| Quick Start field tables | Add "subset" disclaimer + link | 1 page |
| "What is MoFaCTS" repeats | Consolidate to Home + Student-Overview | 2 pages |
| Terminology notes | Keep in Student-Overview only | 1 page |
| pFunc documentation | Move to Learning-Algorithms-Reference exclusively | 2 pages |
| Boilerplate footer | Remove "Questions? Check FAQ" from all pages | ~20 pages |

---

## Clarity Report

### Ambiguous Terms and Suggested Definitions

| Term | Where Used | Problem | Suggested Fix |
|---|---|---|---|
| "content module" | Admin-Reference, Student-Overview | Used interchangeably with "lesson" without always flagging the synonym | Add to Glossary with explicit "Legacy synonym for lesson" note. Already partially addressed; enforce consistency. |
| "schedule" (in assessment sessions) | Assessment Sessions | Used to mean both the generated trial sequence and the configuration template | Define in Glossary: "Schedule: the generated, per-student sequence of trials for an assessment unit, produced from the assessment session template." |
| "template" (overloaded) | Video Sessions, Assessment Sessions | Means `unitTemplate` in video context, `conditiontemplatesbygroup` in assessment context | Disambiguate in Glossary. Use "unit template" and "group template" as distinct terms. |
| `d(value, fallback)` notation | Data-Output | JavaScript helper notation used without explanation | Replace with a note at top of Data Output: "`d(x, y)` means 'use x if available, otherwise y (default).'" |
| "Root TDF" vs "Sub-TDF" | Admin-Reference (Content Upload section) | Mentioned but never defined | Add to Glossary: "Root TDF: the primary TDF that may contain multiple randomized conditions (sub-TDFs) for experiment assignment." |

### Sections Requiring Rewrite

#### 1. Assessment Sessions — `conditiontemplatesbygroup` Explanation (Critical)

**Current state:** Wall-of-text prose with embedded XML notation for a JSON system. Sentences like "this is a consecutive list of x-y pairs indicating the sequential chunks of clusters" are grammatically strained and conceptually overloaded.

**Specific issues:**
- Uses `<clustersrepeated>1 3 3</clustersrepeated>` XML syntax when the actual format is JSON `"clustersrepeated": "1 3 3"`
- References `<grouptemplatenum>` as a deprecated alias for `templatesrepeated` without clearly marking it
- The `group` field explanation packs 4 CSV-encoded sub-fields into one sentence
- The `randomchoices` field is mentioned but has no explanation (just blank space)

**Recommended rewrite strategy:** Convert to:
1. A table of fields with types and descriptions (matching the style used in Content-Creation-Reference-Tables)
2. A worked example with line-by-line annotation
3. Remove all XML notation; use JSON exclusively

#### 2. Data-Output — Column Descriptions (High Priority)

**Current state:** Many column descriptions contain raw JavaScript code (`d(lasta.guiSource, '')`, `isStudy ? "HINT_REQUEST" : "ATTEMPT"`) instead of plain-English descriptions. Several have inline comments like `// where is ttype set?` and `//why?` which are developer notes, not documentation.

**Recommended rewrite:** Replace every JavaScript expression with a plain-English description. Move code references to a "Developer Notes" subsection or inline code comments.

#### 3. Learning Sessions — Variable Table Formatting (Medium Priority)

**Current state:** The `calculateProbability` variable table has broken formatting:
- `p.clusterPrevious CalculatedProbabilities` appears to have a line break in the variable name
- `p.clusterOutcomeHistory` has `JSON.parse (JSON.stringify(card.outcomeStack));` with an extraneous semicolon
- Some rows span multiple lines without proper table formatting

**Fix:** Reformat the table with consistent column widths and ensure no variable names are line-broken.

#### 4. Unit Table in Content-Creation-Reference-Tables (Medium Priority)

**Current state:** Contains multiple typos:
- "mininmum" → "minimum"
- "maximuum" → "maximum"
- "susequent" → "subsequent"
- "inconsequential" should be "non-sequential" (in clusterlist description for Assessment Sessions)

**Fix:** Correct all typos. These are in reference tables that authors will copy-paste from, making accuracy critical.

### Structural Improvements

1. **Content-Creation-and-Posting:** Remove everything below the "Navigation" section. The page should be purely a routing hub, as declared. All reference content should live in Reference Tables.

2. **Video Sessions (710 lines):** Well-structured but very long. Consider splitting into "Basic Video Units" (shorter, for teachers) and "Adaptive Video Logic" (longer, for researchers/advanced authors). The adaptive logic system is a specialist feature.

3. **Admin-Reference:** The page alternates between terse feature descriptions and verbose prose. Normalize to a consistent level of detail. The Content Upload, Data Download, and Class Edit sections read like auto-generated feature specs—tighten the language.

---

## Correctness Report

### Terminology Inconsistencies

| Inconsistency | Locations | Fix |
|---|---|---|
| "Content Module" vs "Lesson" vs "TDF package" | Admin-Reference uses "Content Module" as primary term; Student-Overview and Glossary use "Lesson"; Quick Start uses "TDF package" | Standardize: Use "lesson" in all user-facing docs. Use "TDF package" only when referring to the upload artifact. Add "Content Module" to Glossary as deprecated synonym. |
| "assessmentsession" vs "Assessment Session" | Code uses `assessmentsession` (one word, lowercase). Wiki uses "Assessment Session" (two words, title case). | Keep "Assessment Session" in prose; note the JSON key is `assessmentsession`. |
| "learningsession" vs "Learning Session" | Same pattern as above. | Same fix. |
| `deliveryparams` capitalization | Some pages capitalize as "Delivery Parameters" in headings, others as "deliveryparams" | Use "Delivery Parameters" in headings/prose; `deliveryparams` only when referring to the JSON key. |

### Behavioral Inconsistencies

| Issue | Location | Details |
|---|---|---|
| XML notation in JSON system | Assessment-Sessions.md | References `<clustersrepeated>`, `<randomizeconditionsbygroup>`, `<grouptemplatenum>`, `<permutefinalresult>`, `<assignrandomclusters>`, `<clusterlist>` using XML angle-bracket syntax. The actual system uses JSON. This is a legacy artifact from an earlier XML-based format. **Fix:** Replace all XML examples with JSON equivalents. |
| `useSpellingCorrection` deprecation | Content-Creation-Reference-Tables | Marked "Deprecated: SymSpell path is deprecated; prefer `lfparameter`" but still listed as a valid field. No migration guide provided. **Fix:** Move to a "Deprecated Fields" section with explicit migration instructions. |
| `randomizegroups` status | Assessment-Sessions.md | States "not used in recent memory (could be removed)" but still documented as a valid field. **Fix:** Either confirm it works and document it properly, or mark it deprecated. |
| Double-brace JSON examples | Learning-Sessions.md, Assessment-Sessions.md, Stimulus-Files.md | JSON examples use `{{` and `}}` double braces which are invalid JSON. Likely a template artifact. **Fix:** Replace with single braces `{` and `}`. |

### Outdated or Incorrect Statements

| Statement | Location | Issue |
|---|---|---|
| "Last Updated: 2025-01-12" | Learning-Sessions, Assessment-Sessions, Stimulus-Files, Data-Output, Admin-Reference, Cost-Analysis | 6 pages have a date one year older than the rest of the wiki. Either the pages were not updated during the recent reorganization, or the dates are wrong. **Fix:** Update all dates to reflect actual last-edit date. |
| "Tutor Description Format" | Admin-Reference (TDF Assignment Edit) | Uses "Tutor Description Format" instead of the canonical "Training/Tutor Definition File." **Fix:** Use canonical term from Glossary. |
| Cost Analysis: "t2.medium server" | Cost-Analysis.md | References AWS t2.medium pricing from an older era. Current deployment guidance uses Docker Compose on any Linux host. The cost model may be outdated. **Fix:** Add a note that these are illustrative estimates and may not reflect current AWS pricing. |
| `audioPromptQuestionVolume` / `audioPromptFeedbackVolume` | Audio-and-Speech-Settings | These fields appear in Audio-and-Speech-Settings but not in Content-Creation-Reference-Tables' audio fields table. **Fix:** Add to Reference Tables or confirm they are handled elsewhere. |

### Recommended Corrections

1. **Assessment Sessions:** Full rewrite of the `conditiontemplatesbygroup` section using JSON-only notation. Estimated 2–3 hours.
2. **Data Output:** Replace all JavaScript expressions in column descriptions with plain English. Estimated 1–2 hours.
3. **Learning Sessions variable table:** Fix broken formatting and remove double-brace JSON. Estimated 30 minutes.
4. **Date normalization:** Update all 6 stale dates. Estimated 10 minutes.
5. **Typo corrections:** Fix "mininmum," "maximuum," "susequent," "inconsequential" in Reference Tables. Estimated 5 minutes.

---

## Ease of Use Report

### Onboarding Gaps

| Audience | Current Path | Gap |
|---|---|---|
| **Students** | Student-Overview → practice | Good. No gap for basic use. Speech recognition setup requires Google API key creation which may be beyond many students. |
| **Teachers** | Teacher-First-Hour → Quick Start → Class Setup | Good sequencing. Missing: no screenshot walkthrough of the upload UI. A teacher who has never seen the interface has to guess at button locations. |
| **Content Authors** | Quick Start → Concepts → Reference Tables → Cookbook | Over-fragmented. A teacher creating their second lesson must navigate 4 pages to find a field name. The Reference Tables page is the practical workhorse but is buried one hop too deep. |
| **Developers** | Developer-Documentation-Map → Local Install → Architecture → Data Model | Good. The Documentation Map page is an excellent routing mechanism. Gap: no "first contribution" tutorial beyond the brief workflow in Local Install. |
| **Administrators** | Getting Started → Remote Install → Settings.json | Good. Remote Install is comprehensive and actionable. Gap: no monitoring/alerting setup beyond "use uptime monitor." |
| **Researchers** | Researcher Overview → Data Output / Consent / Citation | **Critical gap.** Researcher Overview is a 15-line stub. Consent-and-Privacy is a pointer page. Citation-and-Attribution has no actual citation. Data Output assumes DataShop expertise. A researcher new to MoFaCTS has no meaningful onboarding path. |

### Missing Workflows

1. **"Create a multiple-choice quiz" end-to-end tutorial.** The information exists across Quick Start, Assessment Sessions, Trial Types, and Stimulus Files, but no single page walks through it from empty file to working quiz.

2. **"Import Anki deck and assign to class" end-to-end.** The Anki page covers import mechanics but doesn't connect to Class Setup. A teacher importing an Anki deck must discover the assignment workflow separately.

3. **"Export and interpret student data" tutorial.** Data Output lists columns but doesn't explain how to answer common questions like "How do I see which students completed the lesson?" or "How do I calculate per-student accuracy?"

4. **"Update a live lesson" workflow.** No page describes the process for modifying a TDF that students are already using—whether to re-upload, what happens to existing progress, and whether to force-reassign.

### Suggested Reorganization

#### Merge Thin Researcher Pages

Consolidate Researcher-Overview, Consent-and-Privacy, Citation-and-Attribution, and Experiment-Routes into a single **Researcher Guide** page with four sections. Currently these are 4 pages averaging 12 substantive lines each. A single page would be more useful and easier to maintain.

#### Promote Reference Tables

Content-Creation-Reference-Tables is the most-used reference page for working authors, but it is positioned as a sub-page of the Content-Creation-and-Posting hub. Consider either:
- (a) Adding it directly to the sidebar under "For Teachers," or
- (b) Renaming it to something shorter ("TDF Field Reference") for better scannability.

#### Sidebar Improvements

The current sidebar lists 15+ pages in the "For Teachers" section. Add visual grouping:

```
## For Teachers and Content Creators
**Getting Started**
- Teacher: First Hour
- Quick Start Guide

**Authoring Reference**
- Content Creation Overview
- TDF Field Reference
- Cookbook
- Trial Types Reference
- Stimulus Files

**Session Types**
- Learning Units
- Assessment Units
- Video Units

**Operations**
- Class Setup and Assignment
- Audio & Speech Settings
- Data Output and Reports
```

### Improvements to Navigation and Structure

1. **Add breadcrumb context.** Several deep pages (e.g., Content-Creation-Cookbook) have no indication of where they sit in the hierarchy. A one-line breadcrumb like "Content Creation > Cookbook" at the top would help.

2. **Remove the "Questions? Check the FAQ or report issues on GitHub" footer** from all pages. It appears on ~20 pages identically and adds no value beyond the sidebar links.

3. **Add "Prerequisites" callouts** to advanced pages. Assessment Sessions and Video Sessions assume familiarity with stimulus files, trial types, and basic TDF structure. A "Before reading this page, ensure you understand X, Y, Z" box would prevent readers from getting lost.

---

## Prioritized Action Plan

### High Impact, Low Effort (Do First)

| # | Action | Pages | Time |
|---|---|---|---|
| 1 | Delete duplicated uiSettings block from Content-Creation-and-Posting | 1 | 15 min |
| 2 | Fix 4 typos in Content-Creation-Reference-Tables | 1 | 5 min |
| 3 | Update 6 stale "Last Updated" dates | 6 | 10 min |
| 4 | Replace double-brace `{{` `}}` JSON in Learning Sessions, Assessment Sessions, Stimulus Files | 3 | 15 min |
| 5 | Add "subset" disclaimer to Quick Start field tables | 1 | 5 min |
| 6 | Remove `// where is ttype set?` and `//why?` developer comments from Data Output | 1 | 5 min |
| 7 | Fix broken variable names in Learning Sessions table (`p.clusterPrevious CalculatedProbabilities`) | 1 | 10 min |

### Medium Effort Structural Improvements (Do Next)

| # | Action | Pages | Time |
|---|---|---|---|
| 8 | Trim all See Also sections to ≤5 contextually relevant links | ~25 | 2 hr |
| 9 | Remove boilerplate "Questions?" footer from all pages | ~20 | 30 min |
| 10 | Rewrite Assessment Sessions `conditiontemplatesbygroup` in JSON-only format with structured table | 1 | 2–3 hr |
| 11 | Rewrite Data Output column descriptions in plain English | 1 | 1–2 hr |
| 12 | Consolidate 4 researcher pages into single Researcher Guide | 4→1 | 1 hr |
| 13 | Add 4 annotated screenshot sets (upload, assign, dashboard, export) | 4+ pages | 3–4 hr |
| 14 | Add prerequisite callouts to Assessment Sessions, Video Sessions, Learning Sessions | 3 | 30 min |

### Long-Term Architectural Documentation Improvements

| # | Action | Time |
|---|---|---|
| 15 | Create end-to-end tutorial: "Build a multiple-choice quiz from scratch" | 2–3 hr |
| 16 | Create end-to-end tutorial: "Import Anki deck and assign to class" | 1–2 hr |
| 17 | Create end-to-end tutorial: "Export and interpret student data" | 2 hr |
| 18 | Create "Updating a live lesson" operational guide | 1 hr |
| 19 | Split Video Sessions into basic (teacher) and advanced (researcher) pages | 2 hr |
| 20 | Build sidebar sub-grouping with visual hierarchy | 1 hr |
| 21 | Expand Glossary with "schedule," "template" disambiguation, "root TDF," "sub-TDF" | 30 min |
| 22 | Implement doc maintenance workflow (see below) | 1 hr |

---

## Optional Advanced Analysis

### Proposed Documentation Information Architecture

```
HOME (role router)
├── FOR STUDENTS
│   └── Student Overview (self-contained, includes FAQ excerpt)
│
├── FOR TEACHERS & AUTHORS
│   ├── Teacher: First Hour (orientation map)
│   ├── Quick Start: Content Creation (hands-on tutorial)
│   ├── Class Setup and Assignment Workflow (end-to-end ops)
│   ├── Anki Import Guide (specialized import)
│   ├── AUTHORING REFERENCE
│   │   ├── Content Creation Concepts (mental model)
│   │   ├── TDF Field Reference (rename of Reference Tables)
│   │   ├── Content Creation Cookbook (recipes)
│   │   ├── Trial Types Reference
│   │   ├── Stimulus Files Reference
│   │   └── Audio & Speech Settings
│   └── SESSION TYPES
│       ├── Learning Sessions (adaptive units)
│       ├── Assessment Sessions (fixed-sequence units)
│       └── Video Units & Adaptive Logic
│
├── FOR ADMINISTRATORS
│   ├── Getting Started: Installation (path chooser)
│   ├── Local Install (development)
│   ├── Remote Install (production)
│   ├── Building from Source
│   ├── Production Upgrade Checklist
│   ├── Settings.json Reference
│   ├── Admin Features Reference
│   ├── Custom Help Page Setup
│   └── Cost Analysis
│
├── FOR DEVELOPERS
│   ├── Developer Documentation Map (routing)
│   ├── Developer Architecture
│   ├── Developer Data Model
│   ├── Developer API Method Contracts
│   └── Learning Algorithms Reference
│
├── FOR RESEARCHERS
│   └── Researcher Guide (merged: overview, consent, citation, experiment routes)
│
├── REFERENCE
│   ├── Glossary (canonical terms)
│   ├── Data Output & Reports
│   ├── Troubleshooting (canonical triage)
│   └── FAQ (conceptual Q&A only)
│
└── META
    ├── Documentation Scope and Policy
    └── Wiki Reorg Execution Plan (internal)
```

### Canonical Terminology Glossary (Additions)

Add these entries to the existing Glossary:

| Term | Proposed Definition |
|---|---|
| Schedule | The generated, per-student sequence of trials for an assessment unit. Produced from the `assessmentsession` configuration template at unit start. |
| Unit template | A reusable unit definition stored in `setspec.unitTemplate`. Used by the adaptive logic system to dynamically insert units based on student performance. Not to be confused with group templates in assessment sessions. |
| Group template | Within assessment sessions, the pattern defined by `conditiontemplatesbygroup` that specifies how clusters are repeated and scheduled within each condition group. |
| Root TDF | The primary TDF for a lesson. May contain multiple randomized conditions (sub-TDFs) for experiment assignment. Displayed in Content Manager as the parent entry. |
| Sub-TDF | A condition variant within a root TDF. Not independently visible in Content Manager. Participant counts are tracked per sub-TDF. |
| Content module | Legacy synonym for "lesson." Appears in some admin UI labels. Canonical term is "lesson." |
| `d(x, y)` | Data export notation meaning "use value x if available, otherwise default to y." |

### Single Source of Truth Strategy

The existing Documentation Scope and Policy page establishes the right principle (wiki is canonical). Strengthen it:

1. **Rule: No substantive documentation in repo READMEs.** Repo READMEs should contain at most: one-paragraph project summary, link to wiki, and development-only setup commands. All explanatory content belongs in the wiki.
2. **Rule: `svelte-app/docs/` is for planning documents only.** Planning docs should carry a `Status: Planning` header and an explicit expiration date.
3. **Rule: Wiki pages are the only place where field names and behaviors are authoritatively defined.** If code behavior conflicts with wiki, file a bug—don't silently update only the wiki.

### Documentation Maintenance Workflow

To prevent future drift:

1. **PR template addition.** Add a checkbox to the GitHub PR template: "☐ If this PR changes method signatures, field names, UI labels, or settings behavior, the corresponding wiki page has been updated."
2. **Quarterly review cadence.** Every quarter, one maintainer reviews all "Last Updated" dates. Any page not updated in >6 months gets a freshness review.
3. **Role-based ownership.** Assign wiki page ownership by section:
   - Teacher/Author pages: content lead
   - Admin/Install pages: operations lead
   - Developer pages: engineering lead
   - Researcher pages: PI or research coordinator
4. **Glossary gating.** Any new term introduced in a wiki page must have a corresponding Glossary entry before the edit is merged. Enforce by review convention.

---

**End of Audit Report**
