# Profile and Account Menu

The Account menu is the top-right menu in the authenticated MoFaCTS app. Use **Profile** from that menu to manage your visible account identity, personal OpenRouter configuration, and optional learning profile.

These settings are for ordinary accounts. Passwordless study participants are restricted to their assigned experiment and cannot read, save, test or delete personal OpenRouter settings.

## Account Menu

The Account menu shows your avatar, display name, and role. It also opens **Profile**, **Language**, **Audio Settings**, **Toggle theme**, **Help**, **Tour**, **Documentation**, and **Log out**. **Tour** takes you to Practice and starts its walkthrough. For class enrollment, use [Access your class](Enrolled-Students#access-your-class).

## Visual preferences

Choose **Toggle theme** and select an available theme. The choice applies immediately and is saved in this browser. A saved selection for your account takes precedence over the browser's last selection. If the selected theme is removed or disabled, the app clears the missing choice and uses the available site theme. See [Visual themes](Admin-Reference#visual-themes) for the administrator's controls.

## Interface language

Choose **Language** in the top-right Account menu, or change the interface language on Profile. The choice is saved for your account. Read any inline error before assuming it saved.

Your interface language changes platform labels and messages. It does not translate lesson questions, answers, feedback, or knowledge-component names. The locale catalog includes English, Mandarin Chinese, Hindi, Spanish, Arabic, French, Bengali, Portuguese, Indonesian, and Urdu. English is marked enabled in the source catalog; the other translations are marked draft. Arabic and Urdu use a right-to-left interface. A language choice does not enable the microphone or change a lesson's speech-recognition language.

## Private Account Information

Profile shows your email as read-only account information. Email is used for login and is not shown as your public label when a display name is set.

You can also set your private name. This is for personal communications and is not intended as your public display label.

## Public Profile

Your display name is the public name shown in your Account menu and other user-facing identity surfaces.

Creating or uploading content requires a public display name. It may be anonymous. Lessons can show this creator name and avatar; your private name and email are separate account fields.

Your avatar can be one of:

- initials from your display name
- a selected icon
- an uploaded profile picture

Enter up to 60 characters for your display name. Profile accepts JPEG, PNG, and WebP pictures. The browser crops the center to a square and prepares a 256 × 256 JPEG. The server accepts up to 160 KiB of decoded image data. Use initials or an icon if the image does not save. If you switch away from a picture and save, the old saved picture data is cleared.

## OpenRouter

Profile includes the personal OpenRouter settings used by eligible AutoTutor lessons. [AI-assisted creation](Quick-Start-Content-Creation#ai-assisted-creation) uses deployment settings.

- OpenRouter API key
- OpenRouter model paired with your saved key
- reasoning controls supported by the selected model
- configuration test

Reasoning controls follow the selected model's capabilities. Models with an on/off reasoning mode show a checkbox, models with selectable reasoning effort show only their supported effort choices, and models without an editable reasoning setting show no control.

Save changes to the model and reasoning setting together. A default shown by an editor does not establish that it has been saved. Requests validate the configured model and reasoning level against the current model catalog; an unavailable model or unsupported setting produces an error that requires correction.

Choose an explicit OpenRouter model identifier for the workflow. See where lesson requests get the key, model, and reasoning setting. [OpenRouter configuration](AutoTutor-Sessions#openrouter-configuration)

The API key field hides typed characters. MoFaCTS stores the saved key encrypted on the server; Profile receives its configured status, model and reasoning setting rather than the saved key value. Enter a new key and save to replace it, or use Profile's delete control to remove it. Leaving the key field blank preserves a saved key.

The configuration test validates the model and reasoning selection against the model catalog and checks for a stored key. The server can refresh its public catalog during that check. If you enter a new key before testing, the test stores it. The result describes storage status. A generation request is needed to establish that the provider accepts the key.

## Learning profile

At the bottom of Profile, describe how you like explanations, the knowledge and
skills you bring, relevant learning and experience, and your interests or hobbies.
These optional descriptions help SPARC personalize explanations and examples.
Reported skills do not count as assessed mastery, and the descriptions do not change
how answers are assessed.

Enter one description per line, up to eight per field and 240 characters per
description. Use plain text without tabs or other control characters. Select **Save learning profile** to save this section independently
of the account settings above. Clear a field and save to remove its descriptions.
Inline messages report validation errors and successful saves.

When you navigate away with unsaved edits, Profile keeps the draft and asks whether
to **Save changes** or **Discard changes**. Save changes saves both edited sections
before continuing; validation or save errors keep you on Profile. Press Escape to
dismiss the confirmation and keep editing. Saving either profile section independently
preserves the other section's unsaved draft.

Descriptions are sent to the AI tutor and retained with shared instructional-library
records. Avoid sensitive personal information. Changes apply to newly generated
instruction; resuming a saved turn preserves its accepted content.

If a lesson is already open, it reads your updated descriptions when its next
instructional request starts, once the saved profile has reached that browser.
An instruction already being generated keeps the descriptions it started with.
Clearing a field removes it from your current learning profile; it does not erase
descriptions retained with earlier instructional-library records.

The teacher persona is configured by the lesson author in the lesson TDF. See
[Teacher persona](AutoTutor-Sessions#teacher-persona)
for the categories and authoring example.

## See Also

- [Student Overview](Student-Overview)
- [Audio and Speech Settings](Audio-and-Speech-Settings)
- [AutoTutor Sessions](AutoTutor-Sessions)
- [Glossary](Glossary)
