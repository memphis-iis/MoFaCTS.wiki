# Audio & Speech Settings

For researchers and other content authors configuring lesson audio. Learners can start with [Audio Settings](Student-Overview#speech-recognition).

---

## Overview

Use these TDF fields to configure speech recognition (SR) and text-to-speech (TTS). API keys, language, voice, and authored audio defaults live in `tutor.setspec`. Units can override microphone eligibility and prompt mode. Card timing uses `deliverySettings`.

![Audio Settings page](images/screenshots/10-audio-settings.png)

On mobile, the same controls stack vertically:

![Audio Settings mobile layout](images/screenshots/14-audio-settings-mobile.png)

### Dashboard audio indicators

The lesson's headphones and microphone indicators reflect the effective audio settings. An available API key alone does not mean the feature is enabled. The indicator's tooltip distinguishes an enabled feature, a missing key, a feature disabled for the lesson, and a feature turned off in the learner's settings. Check both the lesson configuration and the learner's Audio Settings when diagnosing an inactive indicator.

---

## Speech Recognition (Microphone Input)

Use the following fields in `tutor.setspec`.

- `speechAPIKey` is an optional Google Cloud Speech credential. Speech requires an authorized lesson, personal, or administrator key. [API key usage](#api-key-usage)
- `audioInputEnabled` accepts a Boolean or `"true"` / `"false"` and defaults to `false`. A unit can set the same field to override its inherited value. Ordinary practice also requires the learner's voice-input switch.
- `audioInputSensitivity` is the approximate microphone energy threshold in dB. Supply an integer from `20` to `80` as a number or numeric string. The default is `60`. Authored audio uses this value. Ordinary practice uses the profile threshold or an explicit learner lesson override. Higher values ignore quieter audio.
- `speechIgnoreOutOfGrammarResponses` discards transcripts outside the active answer set. Use a Boolean or `"true"` / `"false"`. A missing, null, or blank runtime value uses `true`.
- `srfilterclose` removes phonetically close non-target answers from the recognition grammar when a correct answer is being requested. Use a Boolean or `"true"` / `"false"`. A missing, null, or blank runtime value uses `true`. Unrecognized values produce an error.
- `speechOutOfGrammarFeedback` supplies the message shown when the runtime discards an out-of-grammar transcript. Supply a text string or use the default localized message.

An individual stimulus can set `speechHintExclusionList` to comma-separated phrases. If any normalized current answer matches an entry, the engine reports a transcription failure before calling the provider on that typed-answer path. Keep valid current answers out of the list. Use the lesson-level `srfilterclose` control when the goal is to remove close non-target responses from the grammar.

[Audio-related delivery settings](Content-Creation-Reference-Tables#audio-related-delivery-settings) define the transcription attempt limit. Close-response matching checks the numbers in a transcript against the target before accepting a phonetic match. The spoken number-word normalization covers common English forms.

---

## Text-to-Speech & Audio Prompts

The **Test Voice** control requests the public documentation samples for the ten offered
`en-US-Standard-A` through `en-US-Standard-J` voices at
`https://docs.cloud.google.com/text-to-speech/docs/audio/<voice>.wav`. It does not
call paid synthesis or require a provider key. Starting another preview stops the
previous one; leaving Audio Settings stops playback. Playback failures appear in
the existing inline TTS status area in the interface language. [Google Cloud voice samples](https://docs.cloud.google.com/text-to-speech/docs/list-voices-and-types)

Use these fields in `tutor.setspec` for authored prompts.

- `textToSpeechAPIKey` is an optional Google Cloud TTS credential. [API key usage](#api-key-usage)
- `audioPromptMode` accepts `"silent"`, `"question"`, `"feedback"`, or `"all"`, with `"silent"` as the default. In ordinary practice, the inherited mode comes from personal settings or an explicit learner lesson override. Set the field on a unit to override the inherited mode where the audio policy permits it. Unit `"silent"` turns off generated speech.
- `audioPromptVoice` and `audioPromptFeedbackVoice` select the question and feedback voice IDs, respectively. Both default to `"en-US-Standard-A"`.
- `audioPromptQuestionSpeakingRate` and `audioPromptFeedbackSpeakingRate` set the speed multipliers for their channels. Each defaults to `1`. The authored range guidance is `0.25`–`4.0`.
- `audioPromptQuestionVolume` and `audioPromptFeedbackVolume` set the gain for their channels. Each defaults to `0` dB. The authored range guidance is −6 to +6 dB.

Use the separate question and feedback rates for new lessons. The old `audioPromptSpeakingRate` can still be read into session state, but current card speech reads the per-channel settings. The ordinary profile's speed choices range from 0.25× to 2× in 0.25× steps and apply to both channels. The authored rate and gain ranges are editor guidance. Check the chosen voice and provider with the actual lesson.

---

## Unit Overrides

Use top-level unit fields to vary audio behavior within one lesson:

```json
{
  "unitname": "Spoken practice",
  "audioInputEnabled": "true",
  "audioPromptMode": "all",
  "learningsession": { "clusterlist": "0-9" }
}
```

Unit values set microphone eligibility and prompt mode for that unit. During ordinary practice, speech recognition requires the learner's microphone switch as well as enabled lesson or unit input. A learner's silent prompt mode also blocks a unit's prompt-mode activation in ordinary practice. Experiment launches use the authored prompt audio configuration. To apply authored microphone settings automatically and use the same audio behavior on dashboard launches, include `Experiment` in `tutor.setspec.tags`. Matching ignores case and surrounding whitespace. In tagged lessons, voices, rates, volume and sensitivity come from the condition, with platform audio defaults for omitted settings. Saved personal preferences are separate.

For a speaking unit, enable `audioInputEnabled` and verify browser microphone permission and a working Google speech key. Disable input for a typing unit. Use `audioPromptMode: "silent"` to turn off generated prompts in a post-test. A tagged lesson that requires speech and has no available key shows an error at content entry. Key availability and authorization follow [API key usage](#api-key-usage).

---

## Language ownership

Interface language, authored lesson language, recognized-response language, and spoken-output language are separate settings. Platform prompts use the interface locale's voice mapping. Authored speech uses `textToSpeechLanguage` or an explicit voice locale; missing required language information produces an error. Speech recognition defaults to English (`en-US`) when the language is absent or blank, including audio-settings warmup outside a lesson. Existing lessons do not need a language field added. An optional `speechRecognitionLanguage` override may select another supported Google Speech-to-Text code. Repeated authored values retain their first nonblank selection; explicitly malformed or unsupported values report a configuration error. The English default and explicit overrides are independent of the interface locale. Changing the interface language does not translate a lesson or authorize microphone use. Authors should test the actual language and voice configuration for their lesson.

## Delivery Timing & Feedback

Choose a response window that leaves time to hear the prompt and answer. Pre-recorded audio consumes part of that window; generated TTS has its own end-of-playback behavior. The [delivery settings reference](Content-Creation-Reference-Tables#audio-related-delivery-settings) defines `timeuntilaudio` and `prestimulusdisplaytime`, and the [runtime timer contract](Content-Creation-Reference-Tables#runtime-timer-contract) specifies timer starts, resets, and audio interactions.

For data interpretation, use [Trial timing](Data-Output#interpreting-trial-timing). That reference distinguishes measured onset and duration fields from trial-type sentinel values and explains collection builds with an audio-gated countdown.

---

## API Key Usage

The browser records speech and plays generated audio, while MoFaCTS server methods send Google recognition and synthesis requests. Lesson access is checked before the server uses an embedded credential. For an authorized request, credentials are considered in this order: a lesson key, an explicitly supplied personal speech key, the user's saved key, and an administrator-provided key. An access denial stops the request rather than selecting another credential.

This applies to ordinary and experiment launches. Experiment execution authorization allows eligible participants to use configured shared audio keys without exposing those keys or requiring a Profile visit. The experiment tag controls the authored audio settings described in [Unit overrides](#unit-overrides); it does not supply credentials or grant lesson access.

When no Google TTS key is configured, enabled prompts use browser speech synthesis. A Google audio playback error can also trigger browser speech, but a failed server/provider request is reported as an error. Do not assume every Google request failure produces spoken output.

For credentials managed by a learner, see [Profile](Profile-and-Account-Menu). For deployment-wide credentials, see [Admin Reference](Admin-Reference).

---

## Configuration Notes

Field names are case-sensitive. For recorded audio, use [stimulus media references](Stimulus-files-(content)#media-reference-rules) that resolve in the assigned package scope. An unresolved reference can stop delivery.

### Example configuration fragment

This fragment shows the fields within `tutor`. Replace or remove the key placeholders before uploading; they are not valid provider keys.

```json
{
  "setspec": {
    "name": "ExampleLesson",
    "lessonname": "Example Lesson with Audio",
    "audioInputEnabled": "true",
    "audioInputSensitivity": "20",
    "speechAPIKey": "YOUR_GOOGLE_SPEECH_API_KEY",
    "speechIgnoreOutOfGrammarResponses": "true",
    "speechOutOfGrammarFeedback": "Please say one of the possible answers",
    "textToSpeechAPIKey": "YOUR_GOOGLE_TTS_API_KEY",
    "audioPromptMode": "question",
    "audioPromptVoice": "en-US-Standard-B",
    "audioPromptQuestionSpeakingRate": "1.2",
    "audioPromptFeedbackSpeakingRate": "1.0"
  }
}
```

---

## Common use cases

The following are configuration fragments to merge into `tutor`, not complete lesson packages. Replace provider-key placeholders with valid keys before upload, or omit the key field when the workflow uses a configured shared key. Placeholder strings are rejected.

### Enable Speech Recognition Only
```json
{
  "setspec": {
    "speechAPIKey": "YOUR_API_KEY",
    "audioInputEnabled": "true",
    "audioInputSensitivity": "20"
  }
}
```

### Enable Text-to-Speech Only
```json
{
  "setspec": {
    "textToSpeechAPIKey": "YOUR_API_KEY",
    "audioPromptMode": "question",
    "audioPromptQuestionSpeakingRate": "1.0"
  }
}
```

### Enable Both SR and TTS
```json
{
  "setspec": {
    "speechAPIKey": "YOUR_SPEECH_API_KEY",
    "audioInputEnabled": "true",
    "textToSpeechAPIKey": "YOUR_TTS_API_KEY",
    "audioPromptMode": "all"
  }
}
```

### Strict Answer Matching for Speech
```json
{
  "setspec": {
    "speechAPIKey": "YOUR_API_KEY",
    "audioInputEnabled": "true",
    "speechIgnoreOutOfGrammarResponses": "true",
    "speechOutOfGrammarFeedback": "That answer is not in the expected set. Please try again."
  },
  "unit": [
    {
      "deliverySettings": {
        "autostopTranscriptionAttemptLimit": 3
      }
    }
  ]
}
```

---

## Troubleshooting

Start with [microphone checks](Troubleshooting#symptom-speech-recognition-does-not-work) or [text-to-speech checks](Troubleshooting#symptom-text-to-speech-does-not-work) when a lesson's audio is unavailable.

---

## See Also

- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Shared lesson and delivery settings
- [Student Overview](Student-Overview) - Student speech recognition setup
- [Glossary](Glossary) - API key flow definitions
- [Troubleshooting](Troubleshooting) - SR/TTS troubleshooting
