# Developer Data Model

**Last Updated:** 2026-02-15 | **For:** Contributors

Primary collection definitions live in `mofacts/common/Collections.js`.

This file defines shared Meteor/Mongo collections used by both client and server (plus server-only collections and file storage).

## Collection Groups

### Core Learning and Course Data

- `Tdfs` -> `tdfs` (training definition files)
- `Items` -> `stimuli` (learning items/prompts)
- `Histories` -> `history` (trial/performance logs)
- `Assignments` -> `assessments`
- `Courses` -> `course`
- `Sections` -> `section`
- `SectionUserMap` -> `section_user_map`

### Experiment and Session State

- `ComponentStates` -> `component_state`
- `GlobalExperimentStates` -> `global_experiment_state`
- `UserTimesLog` -> `userTimesLog`
- `UserMetrics` -> `userMetrics`
- `UserDashboardCache` -> `user_dashboard_cache`

### Content, Assets, and Configuration

- `Stims` -> `stim_files`
- `itemSourceSentences` -> `item_source_sentences`
- `DynamicAssets` -> FilesCollection `Assets`
- `DynamicSettings` -> `dynaminc_settings` (legacy typo in collection name)
- `DynamicConfig` -> `dynamicConfig`

### Security, Audit, and Utility Collections

- `PasswordResetTokens` -> `passwordResetTokens`
- `AuditLog` -> `auditLog`
- `ErrorReports` -> `errorReports`
- `UserUploadQuota` -> `user_upload_quota`
- `ScheduledTurkMessages` -> `scheduledTurkMessages`
- `ClozeEditHistory` -> `clozeEditHistory`

## Relationship Overview

- User (`Meteor.users`) <-> Section membership via `SectionUserMap`
- Course -> Sections -> Assignments
- TDF (`Tdfs`) -> Items (`Items`) -> Trial history (`Histories`)
- Per-user runtime state in `ComponentStates` and `GlobalExperimentStates`

## Access and Mutation Patterns

- Server-side code should prefer async collection APIs in Meteor 3.x (`findOneAsync`, `insertAsync`, `updateAsync`, etc.).
- Client-side minimongo reads are still synchronous.
- Sensitive writes should occur through validated methods in `mofacts/server/methods.js`.

## Security Notes

- `ComponentStates` and `GlobalExperimentStates` include collection `allow` rules tied to user ownership.
- `DynamicSettings` updates are restricted to admin-role users.
- `DynamicAssets` upload path validates auth, extensions, filename safety, and quotas.

## Naming Caveats

- JS variable names and Mongo collection names can differ.
- `DynamicSettings` intentionally uses `dynaminc_settings` for backward compatibility.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Local Install](Local-Install)
- [Developer Architecture](Developer-Architecture)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)
- [Developer Documentation Map](Developer-Documentation-Map)
