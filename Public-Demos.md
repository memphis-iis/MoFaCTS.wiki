# Public demonstrations

**Last Updated:** 2026-08-26 | **For:** Administrators, content owners, and researchers

The public overview offers three anonymous product demonstrations. These are product demonstration sessions, not human-subject research, and their activity must not be used for effectiveness claims or presented as observed research results.

## Launch and account contract

The public client submits only `student`, `teacher`, or `researcher`. Server-owned configuration maps that kind to an allowlisted experiment target, creates a cryptographically random participant identity, issues the login token, and sets an expiry exactly 24 hours after creation. Client-supplied usernames, TDF IDs, targets, and expiry values are rejected.

Only the active kind, resolved target, and expiry are kept in tab session storage. Refresh resumes the existing authenticated demonstration. Opening a public demo while signed in to an ordinary account returns to `/home`; the real account is never replaced silently.

## Content ownership

The canonical packages are in `C:\dev\mofacts_config`:

- `Public Demo Student Maps`: 12 attributed WebP maps derived from Wiki World Maps; typed recall, immediate feedback, standard adaptive scheduling, 12 scored responses or four minutes.
- `Public Demo Teacher AutoTutor`: the Natural Selection SPARC AutoTutor content using `openai/gpt-5.4-nano`, the live configured OpenRouter provider, the regular 25-turn limit, and the $0.20 session cost cap. There is no scripted or alternate-model substitute.
- `Public Demo Researcher 2x2`: a root TDF with adaptive/fixed scheduling crossed with typed/multiple-choice response. It uses `loadbalancing: "min"` and `countcompletion: "beginning"`; returning participants keep their assigned child TDF. The completion table is explicitly illustrative mock data.

Upload each complete package through the normal package workflow. Condition filenames and stimulus references are package-owned. Do not edit the canonical 200-country Wiki World Maps lesson to alter the public subset.

## Retention and cleanup

Demo accounts are tagged with `profile.createdBy = "publicDemo"`, kind, target, creation time, and expiry. Startup and hourly cleanup select expired tagged accounts through the `public_demo_expiration` index and delete linked histories, experiment state, mappings, time logs, metrics, password-reset records, dashboard/analytics caches, upload quota, login tokens with the account, and identity-specific audit entries. Cleanup runs in bounded, restartable batches and records only aggregate counts and timing.

Ordinary accounts, ordinary experiment participants, condition TDFs, and aggregate condition counters are outside this purge.

## Operations

- Upload all three canonical packages before exposing demo links in a deployed installation.
- Configure a working server-side OpenRouter credential and ensure `openai/gpt-5.4-nano` is available for the teacher demonstration. Provider or model failure is shown as unavailable and logged without credentials or learner content.
- Public-demo OpenRouter calls have a separate tagged-account quota; normal authenticated accounts and ordinary experiment participants are unaffected.
- Public/auth/demo interface strings exist for all ten target UI locales. Authored demonstration lessons remain English and are labeled as such.
- Verify the routes, mobile layout, keyboard focus, reduced motion, and Arabic/Urdu RTL after changing themes or public copy.
