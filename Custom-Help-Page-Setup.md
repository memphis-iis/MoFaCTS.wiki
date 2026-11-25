# Custom Help Page Setup

Administrators can publish a Markdown help page for the active theme. Use it for support information that signed-in and signed-out visitors can read at `/help`.

## Where Custom Help Lives

The upload replaces `theme.help.markdown` in the active theme and enables it immediately. If the active theme is a read-only system theme, MoFaCTS makes an editable copy and activates the copy before saving the help text. Changing the active theme can change which help content appears.

## Who Can Edit It

- Only users with `admin` role can set or remove custom help.
- Server methods enforce this (`setCustomHelpPage`, `removeCustomHelpPage`).

## How to Configure

1. Sign in as an administrator and open **Theme → Custom Help Page**.
2. Choose a file ending in `.md`, at or below 1 MiB (1,048,576 bytes).
3. Select **Upload Custom Help File**. Check the upload status before leaving the page.
4. Open **Help** and check links and images from networks your readers use.

To remove the text from the active theme, select **Remove Custom Help & Use Default Wiki** and confirm. The Help page then shows the published Brand Profile support link. Keep your Markdown file if you plan to restore it later.

## Runtime Behavior

The page renders sanitized Markdown. Use headings, lists, tables, links, and images. Link anchors stay on the page. Other links open in a new tab. Relative links and image paths resolve from the site root, independent of where you stored the Markdown file. Supply a URL for each image. This control uploads only the Markdown text. Embedded frames and form controls are removed.

## Availability

Visitors need a connection to the MoFaCTS site. If the active theme's help is empty or disabled, the page uses the support destination in the published Brand Profile. Use [Deployment branding](Admin-Reference#deployment-branding) to change that destination. A load error appears in the Help page when the content or Brand Profile cannot be retrieved.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Admin Features Reference](Admin-Reference)
- [Settings.json Reference](Settings-json-Reference)
- [Troubleshooting](Troubleshooting)
