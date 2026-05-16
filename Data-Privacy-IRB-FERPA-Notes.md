# MoFaCTS Data Privacy, IRB, and FERPA Notes

**Status:** Reference
**Last Updated:** 2026-04-24
**Source:** Current wiki guidance aligned with the public repository docs.

## Purpose

This document helps researchers and instructors plan compliant use of MoFaCTS in studies and courses that involve student data.

It is written for graduate-student researchers and instructors who may not be full-time software developers.

## Scope and Legal Notice

- This is operational guidance, not legal advice.
- Your institution's IRB, privacy office, and counsel make final compliance decisions.
- Requirements can differ by institution, funding source, and jurisdiction.

## What Data MoFaCTS Handles

MoFaCTS stores learning and course operations data in MongoDB collections (see `mofacts/common/Collections.ts`), including:

- Account and roster linkage data (user and section/course membership).
- Learning interaction logs (`history`, `userTimesLog`, state collections).
- Instructor-authored content (TDFs, stimuli, settings, assets).
- Operational/audit artifacts (`auditLog`, error reports, reset tokens).

Data export paths are implemented in:

- `mofacts/server/methods/analyticsMethods.ts` (`downloadDataByTeacher`, `downloadDataByClass`, `downloadDataByFile`, `downloadDataById`)
- `mofacts/server/experiment_times.ts` (DataShop-style tab-delimited export formatting)

## Data Lifecycle Checklist for IRB Protocols

Use this checklist when drafting your protocol or amendment:

1. Define data elements:
   List exactly which fields you collect, and why each one is needed.
2. Minimize direct identifiers:
   Prefer pseudonymous IDs over names/emails in analysis datasets whenever possible.
3. Define access boundaries:
   Specify which roles (student, instructor, admin, analyst) can access raw vs de-identified exports.
4. Define retention and destruction:
   State how long raw identifiable data is kept and how it will be destroyed or archived.
5. Define export controls:
   Document where export files are stored, who can download them, and whether encryption is required.
6. Define incident handling:
   Include contact/escalation steps for potential data exposure events.

## FERPA Notes (US Education Context)

FERPA generally applies to education records maintained by institutions that receive US Department of Education funds.

Practical implications for MoFaCTS deployments:

1. Establish institutional role and authority:
   Confirm whether the research/deployment qualifies under school official or studies-related FERPA pathways before data sharing.
2. Share the minimum needed data:
   Export only fields required for the approved educational or research purpose.
3. De-identify for broader sharing:
   Remove direct identifiers and assess re-identification risk before sharing outside the authorized team.
4. Document governance:
   Keep written procedures for who can access exports, where files are stored, and how long they are retained.
5. Align notices and agreements:
   Ensure institutional notices, data-use agreements, and lab SOPs reflect the actual MoFaCTS workflow.

## IRB Notes (Human Subjects Research)

If MoFaCTS data is used for research, IRB review is often required unless the activity is determined not to be human-subjects research or qualifies for an exemption.

For IRB submissions, include:

- Study purpose and educational context.
- Data dictionary of collected fields.
- Consent/assent and privacy language.
- Risk assessment (including re-identification risk from logs).
- Security controls (authentication, role-based access, encryption at rest/in transit where used).
- Retention and destruction timeline.

## GDPR and Other Non-US Contexts

For institutions with EU/EEA participants or cross-border collaboration:

1. Identify a lawful basis for processing (for example, public task, consent, or legitimate interests as applicable).
2. Apply data minimization and storage limitation principles.
3. Define data-subject rights handling (access, rectification, erasure where applicable).
4. Document controller/processor responsibilities and hosting locations.

Coordinate with institutional privacy officers for jurisdiction-specific requirements.

## Recommended Operational Baseline for MoFaCTS Teams

1. Use separate environments for production, staging, and local testing.
2. Restrict production export permissions to authorized instructor/admin roles.
3. Store exports in institution-approved storage (not personal cloud drives).
4. Keep secrets out of repos and rotate credentials on staff turnover.
5. Log protocol IDs and approved data uses in project docs.
6. Review privacy posture at least once per semester.

## Canonical References

- FERPA regulations (34 CFR Part 99): https://www.ecfr.gov/current/title-34/subtitle-A/part-99
- HHS human-subjects regulations / Common Rule (45 CFR Part 46): https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-A/part-46
- GDPR (EU 2016/679 consolidated text): https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng

## Related MoFaCTS Docs

- `DATA_MODEL.md`
- `SECURITY.md`
- `https://github.com/memphis-iis/mofacts/wiki/Learning-Algorithms-Reference`
- `https://github.com/memphis-iis/mofacts/wiki/Local-Install`



