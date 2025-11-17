# Audio & Speech Settings

**Last Updated:** 2025-01-16 | **For:** Teachers & Content Creators | **Level:** Intermediate to Advanced

---

## Overview

The tables below summarize every JSON tag that controls speech recognition (SR) or text-to-speech (TTS) behaviour in `mofacts_config` tutor files. All settings live inside the tutor `setspec` unless otherwise noted. Values are stored as strings in JSON (e.g. `"true"`).

---

## Speech Recognition (Microphone Input)

| Setting | Location | Options | Default | Description |
|---------|----------|---------|---------|-------------|
| `speechAPIKey` | `setspec` | Google Cloud Speech API key | _unset_ | Required for SR; without a key the microphone toggle is hidden. |
| `audioInputEnabled` | `setspec` | `"true"` \| `"false"` | `"false"` | Enables SR for the lesson. Must be `"true"` _and_ the user must toggle the mic on in the UI. |
| `audioInputSensitivity` | `setspec` | `0`-`60` (integer) | `20` | Microphone energy threshold presented on the profile slider. Higher values ignore quieter audio. |
| `speechIgnoreOutOfGrammarResponses` | `setspec` | `"true"` \| `"false"` | `"false"` | When `"true"`, SR ignores transcripts that are not in the current answer set. |
| `speechOutOfGrammarFeedback` | `setspec` | string | `"Response not in answer set"` | Message shown when an out-of-grammar transcript is discarded. |
| `autostopTranscriptionAttemptLimit` | `deliveryparams` | integer (count) | _unset_ | Maximum number of SR attempts before the system stops listening automatically. |

---

## Text-to-Speech & Audio Prompts

| Setting | Location | Options | Default | Description |
|---------|----------|---------|---------|-------------|
| `enableAudioPromptAndFeedback` | `setspec` | `"true"` \| `"false"` | `"false"` | Advertises that the lesson supports audio prompts/feedback (shows the headphone icon). |
| `textToSpeechAPIKey` | `setspec` | Google Cloud TTS key | _unset_ | If set, server-side TTS is used; otherwise the browser fallback voice handles prompts. |
| `audioPromptMode` | `setspec` | `"silent"` \| `"question"` \| `"feedback"` \| `"all"` | `"silent"` | Default prompt mode applied when a learner opens the lesson. Users can toggle modes in the Audio dialog. |
| `audioPromptVoice` | `setspec` | Google/SSML voice id | `"en-US-Standard-A"` | Voice used for question prompts (when TTS is available). |
| `audioPromptFeedbackVoice` | `setspec` | Google/SSML voice id | `"en-US-Standard-A"` | Voice used for feedback prompts. |
| `audioPromptQuestionSpeakingRate` | `setspec` | 0.25-4.0 (float) | `1` | Speed multiplier for question prompts. |
| `audioPromptFeedbackSpeakingRate` | `setspec` | 0.25-4.0 (float) | `1` | Speed multiplier for feedback prompts. |
| `audioPromptQuestionVolume` | `setspec` | -6 to 6 (dB) | `0` | Gain applied to question prompts. |
| `audioPromptFeedbackVolume` | `setspec` | -6 to 6 (dB) | `0` | Gain applied to feedback prompts. |
| `audioPromptSpeakingRate` | `setspec` | 0.25-4.0 (float) | `1` | Legacy overall speaking rate; used if voice-specific rates are omitted. |

---

## Delivery Timing & Feedback

| Setting | Location | Options | Default | Description |
|---------|----------|---------|---------|-------------|
| `timeuntilaudio` | `deliveryparams` | integer (ms) | `0` | Delay before playing question audio/TTS for a prompt. |
| `timeuntilaudiofeedback` | `deliveryparams` | integer (ms) | `0` | Delay before playing feedback audio after a response. |
| `prestimulusdisplaytime` | `deliveryparams` | integer (ms) | _unset_ | Optional pre-stimulus display period before SR/TTS begins. |

---

## API Key Usage

### How API Keys Work

- **In experiment logins** (and other routes that set `useEmbeddedAPIKeys` to `true`), the lesson's embedded keys (`speechAPIKey`, `textToSpeechAPIKey`) are sent directly to Google for both SR and TTS.

- **In the normal profile flow** (`useEmbeddedAPIKeys` remains `false`):
  - **Text-to-Speech** still uses the embedded `textToSpeechAPIKey` when present; if the call fails the browser's `speechSynthesis` API is used as a fallback.
  - **Speech Recognition** first tries the learner's saved key (`Meteor.user().speechAPIKey`). If none is stored, prompt the learner to enter one or switch to a flow that enables `useEmbeddedAPIKeys`; otherwise SR requests only reach Google automatically during experiment sessions.

---

## Configuration Notes

### Important Reminders

- **All settings are case-sensitive** and must remain strings (`"true"`, not `true`).
- **When no `textToSpeechAPIKey` is present**, MoFaCTS falls back to the browser's built-in `speechSynthesis` for any enabled prompts.
- **Learners can override** prompt modes (`silent`, `question`, `feedback`, `all`) and mic use during a session; the values above only establish the starting configuration.

### Example Configuration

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
    "enableAudioPromptAndFeedback": "true",
    "textToSpeechAPIKey": "YOUR_GOOGLE_TTS_API_KEY",
    "audioPromptMode": "question",
    "audioPromptVoice": "en-US-Standard-B",
    "audioPromptQuestionSpeakingRate": "1.2",
    "audioPromptFeedbackSpeakingRate": "1.0"
  }
}
```

---

## Common Use Cases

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
    "enableAudioPromptAndFeedback": "true",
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
    "enableAudioPromptAndFeedback": "true",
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
  "units": [
    {
      "deliveryparams": {
        "autostopTranscriptionAttemptLimit": 3
      }
    }
  ]
}
```

---

## Troubleshooting

### Speech Recognition Not Working

1. **Check API key**: Ensure `speechAPIKey` is set in `setspec`
2. **Check enabled flag**: Ensure `audioInputEnabled` is `"true"`
3. **Check user permission**: User must enable microphone in browser
4. **Check microphone sensitivity**: Try adjusting `audioInputSensitivity` (default: 20)
5. **Check browser**: Chrome/Edge work best; Firefox/Safari have limitations

### Text-to-Speech Not Working

1. **Check API key**: Ensure `textToSpeechAPIKey` is set in `setspec`
2. **Check enabled flag**: Ensure `enableAudioPromptAndFeedback` is `"true"`
3. **Check prompt mode**: Ensure `audioPromptMode` is not `"silent"`
4. **Check browser fallback**: If no API key, browser's `speechSynthesis` will be used
5. **Check voice ID**: Ensure `audioPromptVoice` is a valid Google TTS voice

### Audio Too Fast/Slow

- Adjust `audioPromptQuestionSpeakingRate` and `audioPromptFeedbackSpeakingRate`
- Valid range: 0.25-4.0 (1.0 = normal speed)
- Example: `"1.5"` = 1.5x speed, `"0.75"` = 0.75x speed

### Audio Too Quiet/Loud

- Adjust `audioPromptQuestionVolume` and `audioPromptFeedbackVolume`
- Valid range: -6 to 6 (dB)
- Example: `"2"` = +2dB louder, `"-2"` = -2dB quieter

---

## 📚 See Also

- **[Content Creation Overview](Content-Creation-and-Posting)** - Complete TDF reference
- **[Learning Sessions](learningsession-(learning-units))** - Create adaptive learning units
- **[Assessment Sessions](assessmentsession-(assessment-units))** - Create tests and quizzes
- **[Trial Types Reference](Trial-Types-Reference)** - Understanding different trial types
- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Student Overview](Student-Overview)** - Student-facing documentation

---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
