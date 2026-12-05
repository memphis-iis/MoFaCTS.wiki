# MoFaCTS Data Privacy, IRB, and FERPA Notes

Use this reference to describe MoFaCTS data flows and responsibilities in a study protocol or course data plan. It is intended for researchers and instructors planning use of student data.

## Scope and Legal Notice

Use the data flow and lifecycle below in your institutional review. Your institution's IRB, privacy office, and counsel determine which requirements apply to the planned activity, data, funding, and jurisdictions.

## What Data MoFaCTS Handles

MoFaCTS stores learning and course operations data in MongoDB collections (see `mofacts/common/Collections.ts`), including:

- Account and roster linkage data (user and section/course membership).
- Learning interaction logs (`history`, `userTimesLog`, state collections).
- Instructor-authored content (TDFs, stimuli, settings, assets).
- Operational/audit artifacts (`auditLog`, error reports, reset tokens).

Check who owns each lesson and who can request the relevant export when drafting the data plan. Treat `Anon Student Id` as an identifier that can contain the learner's username. [Download permissions](Data-Output#choose-what-to-download) · [Identity columns](Data-Output#identity-and-condition-columns)

Owned-lesson export preparation creates private temporary files on the server. Include those files, saved downloads, and backups in the storage and retention plan. See [owned export cleanup](Data-Output#row-order) and [backup archive contents](Admin-Reference#create-and-verify-an-archive). A deletion from the active application leaves earlier downloads and backups under their separate retention procedures. After a restore, reconcile active records with your retention and deletion decisions.

AI tutoring and AI-assisted authoring send the applicable prompts, source material and dialogue context to the configured provider. Speech features can send audio or text to their configured service. Document these external data flows, provider terms and retention choices in the institutional review. Saved Profile and administrator provider keys are encrypted in server storage. Profile reads OpenRouter key status rather than its saved value; Google recognition and synthesis requests pass through authorized server methods. [Profile](Profile-and-Account-Menu#openrouter) and [Audio Settings](Audio-and-Speech-Settings#api-key-usage) describe the corresponding controls and checks.

Keep Prolific operational identities and private return links within the restricted study workflow. Routine history downloads use the [opaque participation key](Data-Output#identity-and-condition-columns). Temporary public demos have their own [expiry and cleanup policy](Public-Demos#retention-and-cleanup). Set separate study and course retention. Gaze and skeleton prototypes process camera data in browser memory. Simulation research traces follow a separate [access and storage contract](Data-Output#trace-integrity-and-research-access).

Optional learner-profile and teacher-persona descriptions accompany AI instruction requests and can remain in shared instructional-library records. Clearing the current profile does not erase descriptions saved with earlier instruction. Describe that retention when inviting participants to use personalization, and avoid collecting sensitive descriptions. [Learning profile](Profile-and-Account-Menu#learning-profile)

SPARC citation and speech-recognition browser diagnostics omit learner answers, quotations, transcripts and dialogue excerpts even when administrator logging is enabled. They retain structural counts, timings and outcomes; persisted citation warnings remain text-free. Saved learner history and provider requests still carry the content required by their respective contracts. Treat diagnostic captures, backups and screenshots according to the institutional data plan.

An ordinary account's trial timing error can send a session snapshot, saved experiment state, browser metadata, and log details to the server's error-report store. The summary-mail job uses projected report fields such as account label, page, time, description, and user agent. Include error reports and those mailed copies in the retention plan. Study-only accounts and private experiment sessions skip the current error-report path.

## Data Lifecycle Checklist for IRB Protocols

Use this checklist when drafting your protocol or amendment:

1. List the fields you collect, why each is needed, and what data goes to each configured provider.
2. Prefer pseudonymous IDs in analysis datasets. Assess re-identification risk before broader sharing.
3. Name the people who can read raw records, request exports, use identifiable copies, or receive de-identified datasets.
4. State where those files and backups reside, which protections apply, how long records remain, and how they are destroyed or archived.
5. Name who tracks deletions through restores and who handles suspected exposure.

<a id="canonical-references"></a>

## FERPA Notes (US Education Context)

Ask your institution whether the planned records are covered, which disclosure basis applies, and what the school's notices or agreements must say. The FERPA regulations address school officials, studies conducted for an educational institution, and de-identified disclosures under specific conditions. Bring the actual roles and data flows from the checklist to that review. [U.S. Department of Education FERPA regulations](https://studentprivacy.ed.gov/ferpa)

## IRB Notes (Human Subjects Research)

Ask the institution to determine review, consent, and exemption requirements for the proposed activity. Provide the details from the checklist, the study purpose and educational context, and the draft consent or assent language as applicable. [HHS human-subjects regulations](https://www.hhs.gov/ohrp/regulations-and-policy/regulations/45-cfr-46/index.html)

## GDPR and Other Non-US Contexts

For institutions with EU/EEA participants or cross-border collaboration:

1. Identify a lawful basis for processing (for example, public task, consent, or legitimate interests as applicable).
2. Apply data minimization and storage limitation principles.
3. Define data-subject rights handling (access, rectification, erasure where applicable).
4. Document controller/processor responsibilities and hosting locations.

Confirm applicability and the correct roles and legal basis with institutional privacy officers. [General Data Protection Regulation, EU 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)

## Recommended Operational Baseline for MoFaCTS Teams

1. Keep production, staging2 qualification, the user's regular-staging preview and local testing separate. Follow the [server roles and release procedure](Deployment-Guide); production authorization does not authorize preview-server testing.
2. Limit lesson ownership and exported files to the people authorized by the study/course data plan; application export permission is ownership-based.
3. Store exports in institution-approved storage (not personal cloud drives).
4. Keep secrets out of repos and rotate credentials on staff turnover.
5. Log protocol IDs and approved data uses in project docs.
6. Review privacy posture at least once per semester.

## Related MoFaCTS Docs

- [Data Output](Data-Output)
- [Security Audit Operations](Security-Audit-Operations)
- [Admin Reference](Admin-Reference)
- [Learning Algorithms Reference](Learning-Algorithms-Reference)

Developer ownership: `mofacts/server/methods/analyticsDownloadMethods.ts` authorizes downloads, `mofacts/server/lib/historyExport.ts` formats exports, and `mofacts/common/Collections.ts` identifies stored collections. Review the configured installation and providers when describing an actual deployment.
