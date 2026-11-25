# Audio & Speech Settings

For researchers and other content authors configuring lesson audio. Learners can start with [Audio Settings](Student-Overview#speech-recognition).

---

## Overview

The tables below summarize the JSON fields that control speech recognition (SR) and text-to-speech (TTS) behavior in TDF files. API keys, language, voice, and learner-audio defaults live in `tutor.setspec`; units can override whether SR is enabled and which TTS mode is used; card-delivery timing lives in `deliverySettings`.

![Audio Settings page](images/screenshots/10-audio-settings.png)

On mobile, the same controls stack vertically:

![Audio Settings mobile layout](images/screenshots/14-audio-settings-mobile.png)

### Dashboard audio indicators

The lesson's headphones and microphone indicators reflect the effective audio settings. An available API key alone does not mean the feature is enabled. The indicator's tooltip distinguishes an enabled feature, a missing key, a feature disabled for the lesson, and a feature turned off in the learner's settings. Check both the lesson configuration and the learner's Audio Settings when diagnosing an inactive indicator.

---

## Speech Recognition (Microphone Input)

| Setting | Location | Options | Default | Description |
|---------|----------|---------|---------|-------------|
| `speechAPIKey` | `setspec` | Google Cloud Speech API key | _unset_ | Optional lesson credential. Speech recognition requires an authorized lesson, personal, or administrator key; see [API key usage](#api-key-usage). |
| `audioInputEnabled` | `setspec` | `"true"` \| `"false"` | `"false"` | Enables SR for the lesson. Must be `"true"`; untagged lessons also require the learner's voice-input switch. Experiment-tagged lessons use authored settings automatically. |
| `audioInputEnabled` | `unit` | `"true"` \| `"false"` | inherited | Overrides the lesson SR setting for this unit. Omitting it inherits `setspec.audioInputEnabled`. |
| `audioInputSensitivity` | `setspec` | `20`-`80` (integer) | `60` in profile defaults | Microphone energy threshold presented on the profile slider. Higher values ignore quieter audio. |
| `speechIgnoreOutOfGrammarResponses` | `setspec` | `"true"` \| `"false"` | `"true"` | When `"true"`, SR ignores transcripts that are not in the current answer set. Missing or blank values use the enabled default. |
| `srfilterclose` | `setspec` | `"true"` \| `"false"` | `"true"` | Filters phonetically close non-target answers from the recognition grammar when a correct answer is being requested. Missing or blank values use the enabled default; invalid values are rejected. |
| `speechOutOfGrammarFeedback` | `setspec` | string | `"Response not in answer set"` | Message shown when an out-of-grammar transcript is discarded. |
| `autostopTranscriptionAttemptLimit` | `deliverySettings` | integer (count) | `3` | Maximum number of SR attempts before the system stops retrying transcription for the card. |

---

## Text-to-Speech & Audio Prompts

The **Test Voice** control uses the free documentation samples for the ten offered
`en-US-Standard-A` through `en-US-Standard-J` voices at
`https://docs.cloud.google.com/text-to-speech/docs/audio/<voice>.wav`. It does not
call paid synthesis or require a provider key. Starting another preview stops the
previous one; leaving Audio Settings stops playback. Playback failures appear in
the existing inline TTS status area in the interface language.

| Setting | Location | Options | Default | Description |
|---------|----------|---------|---------|-------------|
| `textToSpeechAPIKey` | `setspec` | Google Cloud TTS key | _unset_ | Optional lesson credential. Google synthesis uses the configured authorized key; browser speech is available when no provider key is configured. |
| `audioPromptMode` | `setspec` | `"silent"` \| `"question"` \| `"feedback"` \| `"all"` | `"silent"` | Default generated spoken-audio mode applied when a learner opens the lesson. Users can toggle modes in the Audio dialog. |
| `audioPromptMode` | `unit` | `"silent"` \| `"question"` \| `"feedback"` \| `"all"` | inherited | Overrides the lesson TTS mode for this unit. Omitting it inherits `setspec.audioPromptMode`; `"silent"` explicitly disables unit TTS. |
| `audioPromptVoice` | `setspec` | Google/SSML voice id | `"en-US-Standard-A"` | Voice used for question prompts (when TTS is available). |
| `audioPromptFeedbackVoice` | `setspec` | Google/SSML voice id | `"en-US-Standard-A"` | Voice used for feedback prompts. |
| `audioPromptQuestionSpeakingRate` | `setspec` | 0.25-4.0 (float) | `1` | Speed multiplier for question prompts. |
| `audioPromptFeedbackSpeakingRate` | `setspec` | 0.25-4.0 (float) | `1` | Speed multiplier for feedback prompts. |
| `audioPromptQuestionVolume` | `setspec` | -6 to 6 (dB) | `0` | Gain applied to question prompts. |
| `audioPromptFeedbackVolume` | `setspec` | -6 to 6 (dB) | `0` | Gain applied to feedback prompts. |
| `audioPromptSpeakingRate` | `setspec` | 0.25-4.0 (float) | `1` | Legacy overall speaking rate; used if voice-specific rates are omitted. |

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

Unit values override the matching lesson values. For untagged lessons, personal microphone and spoken-audio choices remain gates. A lesson with `Experiment` in `tutor.setspec.tags` instead uses the condition and unit audio settings automatically, even when launched from the dashboard. Matching ignores case and surrounding whitespace. Participants do not need a profile setup visit; personal settings and saved personal audio overrides are not changed. Voices, rates, volume, and sensitivity use the condition values and existing audio defaults when omitted. Speaking units enable microphone input; typing units disable it; `audioPromptMode: "silent"` keeps post-tests silent. Browser microphone permission and a working speech API key are still required. A newly provisioned participant can use the configured shared keys before their first answer: audio status checks and provider calls use the same experiment lesson-execution authorization as content reads. Failed key authorization or a missing required speech key blocks the speaking unit instead of switching it to typed input. The tag changes audio policy only; it does not grant access or supply credentials.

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

When no Google TTS key is configured, enabled prompts use browser speech synthesis. A Google audio playback error can also trigger browser speech, but a failed server/provider request is reported as an error. Do not assume every Google request failure produces spoken output. Voice previews use the public samples described above and need no provider key.

For credentials managed by a learner, see [Profile](Profile-and-Account-Menu). For deployment-wide credentials, see [Admin Reference](Admin-Reference).

---

## Configuration Notes

### Important Reminders

- **Field names are case-sensitive.** Many legacy TDF values are serialized as strings, but current delivery display settings also accept booleans/numbers where the schema defines them.
- **Key availability and audio enablement are separate.** A configured shared key can support audio without a key in the TDF; the lesson and learner settings still determine whether it is enabled.
- **Personal audio controls** apply to untagged lessons. Experiment-tagged lessons use the authored condition and unit settings instead.
- **Runtime behavior depends on valid media references**; unresolved audio/media references can fail delivery instead of silently skipping.
- **Speech matching preserves numeric distinctions.** Close-response matching checks the numbers in the recognized response against the target before accepting a phonetic match. The current number-word normalization handles common English forms; do not assume equivalent number-word handling in every language.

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

Use the canonical troubleshooting page: [Troubleshooting](Troubleshooting).

Quick checks:
1. Confirm lesson-level audio settings are present and valid.
2. Confirm referenced media resolves in the assigned package scope.
3. Confirm browser permissions and HTTPS requirements are met.

---

## See Also

- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Shared lesson and delivery settings
- [Student Overview](Student-Overview) - Student speech recognition setup
- [Glossary](Glossary) - API key flow definitions
- [Troubleshooting](Troubleshooting) - SR/TTS troubleshooting
