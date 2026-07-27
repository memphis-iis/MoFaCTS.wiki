# Profile and Account Menu

**Last Updated:** 2026-07-27 | **For:** Students, Teachers, Admins

The Account menu is the top-right menu in the authenticated MoFaCTS app. Use **Profile** from that menu to manage your visible account identity and your personal OpenRouter configuration.

## Account Menu

The Account menu shows your avatar, display name, and role. It also links to Profile, Audio settings, theme selection, teacher selection, Help, Tour, Documentation, and Log out.

## Private Account Information

Profile shows your email as read-only account information. Email is used for login and is not shown as your public label when a display name is set.

You can also set your private name. This is for personal communications and is not intended as your public display label.

## Public Profile

Your display name is the public name shown in your Account menu and other user-facing identity surfaces.

Your avatar can be one of:

- initials from your display name
- a selected icon
- an uploaded profile picture

Uploaded profile pictures are resized before saving. The saved avatar is used by the Account menu. If you remove or replace a picture, stale picture data is cleared when you save Profile.

## OpenRouter

Profile includes personal OpenRouter settings for AutoTutor and AI-assisted content creation workflows:

- OpenRouter API key
- default OpenRouter model
- reasoning controls supported by the selected model
- configuration test

Reasoning controls follow the selected model's capabilities. Models with an on/off reasoning mode show a checkbox, models with selectable reasoning effort show only their supported effort choices, and models without an editable reasoning setting show no control.

OpenRouter may use another compatible provider for the selected model when the first provider is unavailable. This keeps the selected model unchanged while improving request availability.

The API key field is password-style. The key is stored encrypted on the MoFaCTS server and returned to the browser for client-side OpenRouter requests. You can replace it by entering a new key and saving, or delete it from Profile.

The configuration test sends a tiny test request directly from the browser. It does not send lesson content.

## See Also

- [Student Overview](Student-Overview)
- [Audio and Speech Settings](Audio-and-Speech-Settings)
- [AutoTutor Sessions](AutoTutor-Sessions)
- [Glossary](Glossary)
