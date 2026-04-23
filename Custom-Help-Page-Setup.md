# Custom Help Page Setup

**Last Updated:** 2026-03-04 | **For:** Administrators

MoFaCTS can serve a site-specific in-app help page. The client checks for custom help first and falls back to GitHub wiki content when custom help is not set.

## Where Custom Help Lives

- Custom help markdown is stored in the active theme document (`theme.help`) in dynamic settings.
- It is managed through admin controls in the Theme UI (custom help upload panel).
- It is not a file on disk by default; it is stored in application data.

## Who Can Edit It

- Only users with `admin` role can set or remove custom help.
- Server methods enforce this (`setCustomHelpPage`, `removeCustomHelpPage`).

## How to Configure

1. Sign in as an admin.
2. Open the Theme/Admin controls page.
3. Upload a `.md` file in the custom help section.
4. Keep file size under 1 MB.
5. Confirm the status banner shows custom help is active.

## Runtime Behavior and Fallback

1. Help page calls `getCustomHelpPage`.
2. If custom markdown exists and is enabled, it is rendered in-app at `/help`.
3. If no custom help is configured, the Help button opens the online Student Overview wiki page directly.
4. If a user visits `/help` without custom help configured, MoFaCTS redirects them to the online guide URL.

## Offline Implications

- With custom help configured: in-app help remains available without GitHub access.
- Without custom help: help depends on outbound network access to the online Student Overview wiki page.

## Operational Recommendation

Use a local custom help page for production deployments that may have restricted outbound internet access.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Admin Features Reference](Admin-Reference)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)


