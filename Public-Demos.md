# Public demonstrations

The public overview can offer up to three product demonstrations. Visitors use temporary accounts. The researcher view uses illustrative results for exploring the interface. Use research data collected under the study's own protocol when evaluating learning outcomes.

## Launch and account contract

The public client submits only `student`, `teacher`, or `researcher`. Server-owned configuration maps that kind to an allowlisted experiment target, creates a cryptographically random participant identity, issues the login token, and sets an expiry exactly 24 hours after creation. Client-supplied usernames, TDF IDs, targets, and expiry values are rejected.

SPARC checks expiry for temporary demo accounts and for accounts provisioned directly into a marked demo lesson. Directly provisioned accounts have a 24-hour SPARC window from account creation. Relevant OpenRouter requests from these accounts share a maximum of 60 per hour per account and 60 per hour per IP address. Ordinary enrolled learners and participants in unmarked lessons use the ordinary authenticated limits.

The public demo descriptor stores the kind, target, and expiry in the current tab. Refreshing an active, authenticated lesson resumes the existing demonstration. For a signed-out visitor, `/demo/student`, `/demo/teacher`, or `/demo/researcher` opens the corresponding view on the public overview. Start the demonstration with the action on that view. MoFaCTS sends ordinary signed-in accounts to `/home`. An active demo account can continue in its existing lesson, while opening a separate demo URL signs it out. Completing or leaving via the lesson controls returns to the public overview. If the demo session ends while a lesson is open, the app returns to the overview and shows a session-ended message. For research-study entry and return, see [Experiment Routes](Experiment-Routes#ordinary-sign-in-and-experiment-continuation).

## Content ownership

The configuration repository contains these canonical demonstration packages:

- `Wiki World Maps/` is the single source for maps practice and the student public demo; upload `Wiki World Maps.zip`. It contains all 200 attributed WebP maps, typed recall, immediate feedback, and adaptive scheduling, in an Instructions → Practice sequence without gaze tracking. Preserve the existing student-demo TDF identity (`tdf_8daa48f83323621b0009534f`) and `public-demo-student-maps` target. There is no separate student-maps copy.
- `Public Demo Teacher AutoTutor` contains the Natural Selection SPARC dialogue, with its own demo target and TDF identity. It uses the administrator-configured OpenRouter credential and model for the demo account and the package's authored progressive scaffolding limit of 25 turns. The request quota limits call frequency. Provider or model failures make the dialogue unavailable.
- `Public Demo Researcher 2x2`: a root TDF with adaptive/fixed scheduling crossed with typed/multiple-choice response. It uses `loadbalancing: "min"` and `countcompletion: "beginning"`; returning participants keep their assigned child TDF. The completion table is explicitly illustrative mock data.

Upload all three public-demo packages through the normal package workflow. Each TDF carries its stable production identity, and the researcher root carries the ordered IDs of its four condition TDFs. Wiki World Maps is shared with the student demo through this one package. Natural Selection remains separate from its teacher-demo copy through different TDF IDs and package ownership, even though that copy intentionally reuses the canonical filenames and lesson content. Condition filenames and stimulus references are package-owned rather than globally unique.

Normal upload updates matching manageable IDs after confirmation. On a new installation, an incoming ID absent from that system receives a fresh identity; download the installed package to retain that system's IDs for future updates. **Import as copy** is for creating a newly rekeyed family; it must not be used to refresh the three configured demo targets because a copied target would be ambiguous and is rejected.

## Retention and cleanup

Demo accounts are tagged with `profile.createdBy = "publicDemo"`, kind, target, creation time, and expiry. Startup and hourly cleanup select up to 100 expired tagged accounts per pass using the `public_demo_expiration` index. The job deletes their histories, experiment state, enrollment mappings, time logs, metrics, password-reset records, dashboard and history-commit state, upload quota, account tokens, and identity-specific audit entries. It logs aggregate counts and timing. Expiry and cleanup are separate events, so records can remain until a cleanup pass reaches them.

Ordinary accounts, ordinary experiment participants, condition TDFs, and aggregate condition counters are outside this purge.

## Operations

- Install the Student, Teacher, and Researcher public-demo packages before exposing demo links in a deployed installation.
- Before upload, inspect each ZIP for the expected top-level `tdfId`, root `conditionTdfIds`, unique demo target, package-local stimulus references, and media attribution. Same-named files in another package are valid and must remain isolated by TDF, asset, and stimulus-set IDs.
- If old demo records have unresolved filename references, see the [bounded time-log repair](Developer-Reference-Guide#repairing-older-filename-references).
- Configure a working administrator OpenRouter credential and model for the teacher demonstration. Provider or configured-model failure is shown as unavailable and logged without credentials or learner content.
- Public/auth/demo interface strings are required in the deployment Brand Profile for all ten target UI locales. Authored demonstration lessons remain English and are labeled as such.
- Use **Theme → Branding and Landing Page** to show, hide, and reorder audience demos on the public overview and edit their copy. These deployment-wide choices are independent of visual themes.
- Verify the routes, mobile layout, keyboard focus, reduced motion, and Arabic/Urdu RTL after changing a visual theme or publishing a Brand Profile.

## Administrator-only demo content

TDFs with an experiment target beginning with `public-demo-` or a `public-demo` tag are reserved for administrators. The server checks the acting uploader, independently of teacher, owner, sharing, or other upload permissions. Replacing an existing demo still requires admin status when the replacement removes the markers. Content and stimulus editor saves also require admin status for demos; adding demo markers through the content editor is admin-only. These authoring markers do not expand the automatic-login allowlist.
