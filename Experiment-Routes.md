# Experiment Routes

**Last Updated:** 2026-03-04 | **For:** Researchers and developers

This page summarizes route behavior that affects experiment launch, sign-in, and assignment context.

## Route Behavior Model

1. User signs in.
2. Route context resolves account + class/target context.
3. Launch target resolves to allowed experiment content.
4. Runtime initializes experiment state.

If any context check fails, launch can redirect or stop before experiment entry.

## Common Route Context Dependencies

- authenticated user identity
- class selection context (when required)
- target experiment/assignment context
- authorization checks for selected target

## Operator Checks for Route-Related Failures

1. Confirm sign-in succeeded and session is current.
2. Confirm class-select context is present and correct.
3. Confirm assignment exists for that user/class.
4. Confirm target experiment is accessible to that user role.
5. Re-test from a clean session if stale route state is suspected.

## Route-Related Symptoms

- Student signs in but does not reach expected lesson.
- Student lands on home page instead of assigned experiment.
- Launch starts but immediately redirects out of experiment.

Use [Troubleshooting](Troubleshooting) for symptom-level triage and [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) for assignment verification.

## See Also

- [Researcher Guide](Researcher-Guide)
- [Developer Architecture](Developer-Architecture)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)

