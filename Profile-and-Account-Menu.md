# Profile and Account Menu

The Account menu is the top-right menu in the authenticated MoFaCTS app. Use **Profile** from that menu to manage your visible account identity, personal OpenRouter configuration, and optional learning profile.

These settings are for ordinary accounts. Passwordless study participants are restricted to their assigned experiment and cannot read, save, test or delete personal OpenRouter settings.

## Account Menu

The Account menu shows your avatar, display name, and role. It also links to Profile, Audio settings, theme selection, teacher selection, Help, Tour, Documentation, and Log out.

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

Uploaded profile pictures are resized before saving. The saved avatar is used by the Account menu. If you remove or replace a picture, stale picture data is cleared when you save Profile.

## OpenRouter

Profile includes personal OpenRouter settings for AutoTutor and AI-assisted content creation workflows:

- OpenRouter API key
- OpenRouter model used when the content does not supply its own model
- reasoning controls supported by the selected model
- configuration test

Reasoning controls follow the selected model's capabilities. Models with an on/off reasoning mode show a checkbox, models with selectable reasoning effort show only their supported effort choices, and models without an editable reasoning setting show no control.

Save changes to the model and reasoning setting together. A default shown by an editor does not establish that it has been saved. Requests validate the configured model and reasoning level against the current model catalog; an unavailable model or unsupported setting produces an error that requires correction.

Choose an explicit provider/model identifier for the workflow. A missing lesson model does not establish that a particular named model will be selected automatically; profile and administrator configuration participate in resolving the effective model.

OpenRouter may use another compatible provider for the selected model when the first provider is unavailable. This keeps the selected model unchanged while improving request availability.

The API key field hides typed characters. MoFaCTS stores the saved key encrypted on the server; Profile receives its configured status, model and reasoning setting rather than the saved key value. Enter a new key and save to replace it, or use Profile's delete control to remove it. Leaving the key field blank preserves a saved key.

The configuration test validates the model/reasoning selection and checks whether a key is stored. If you enter a new key before testing, that action stores it. It does not call OpenRouter or establish that the provider accepts the key. A successful storage check and a successful AI request are separate outcomes.

## Learning profile

At the bottom of Profile, describe how you like explanations, the knowledge and
skills you bring, relevant learning and experience, and your interests or hobbies.
These optional descriptions help SPARC personalize explanations and examples.
Reported skills do not count as assessed mastery, and the descriptions do not change
how answers are assessed.

Enter one description per line, up to eight per field and 240 characters per
description. Select **Save learning profile** to save this section independently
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
[Configuring personas](Content-Creation-Reference-Tables#teacher-persona)
for the categories and authoring example.

## See Also

- [Student Overview](Student-Overview)
- [Audio and Speech Settings](Audio-and-Speech-Settings)
- [AutoTutor Sessions](AutoTutor-Sessions)
- [Glossary](Glossary)
