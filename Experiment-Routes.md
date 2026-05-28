# Experiment Routes

**Last Updated:** 2026-05-27 | **For:** Experimenters, researchers, and developers

Audience: Researchers can use this page to diagnose launch context without source-code access. Developers can use it with the route implementation when code changes are needed.

This page summarizes route behavior that affects experiment launch, sign-in, and assignment context.

## Route Behavior Model

1. User signs in.
2. Account context resolves in authenticated state.
3. Student class context is selected post-login from dashboard/main menu (not via public sign-in route).
4. Launch target resolves to allowed experiment content.
5. Runtime initializes experiment state.

If any context check fails, launch can redirect or stop before experiment entry.

## Common Route Context Dependencies

- authenticated user identity
- post-login class selection context (student dashboard/main menu)
- target experiment/assignment context
- authorization checks for selected target

## Operator Checks for Route-Related Failures

1. Confirm sign-in succeeded and session is current.
2. Confirm post-login class-select context is present and correct.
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
- [Developer Reference Guide](Developer-Reference-Guide)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)

## Removed Legacy Routes

Legacy public class-coupled sign-in routes were removed from the auth flow:

- `/classes/:teacher`
- `/classes/:teacher/:class`

Class selection is now an authenticated workflow step and does not occur on public sign-in routes.

