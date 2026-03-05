# Content Creation Cookbook

**Last Updated:** 2026-03-04 | **For:** Teachers & Content Creators | **Level:** Intermediate to Advanced

Task-oriented recipes for common authoring patterns. For field definitions, use [Content Creation Reference Tables](Content-Creation-Reference-Tables). For terminology and scope, use [Content Creation Concepts](Content-Creation-Concepts).

## Recipe 1: Minimal Drill Lesson

Use when you want a first functional package with standard feedback.

```json
{
  "setspec": {
    "name": "intro_drill",
    "lessonname": "Intro Drill",
    "stimulusfile": "intro_drill.json",
    "userselect": "true"
  },
  "unit": [
    {
      "unitname": "u1",
      "deliveryparams": {
        "drill": "12000",
        "correctprompt": "1200",
        "reviewstudy": "2000"
      }
    }
  ]
}
```

## Recipe 2: Test-Only Assessment Block

Use when you want no feedback during a quiz-like unit.

```text
offset,forceButton,TYPE,location
0,n,t,0
1,n,t,1
2,n,t,2
```

## Recipe 3: Guided Practice with Prompted Correction (`n`)

Use when wrong answers should show a hint and auto-continue.

```json
{
  "deliveryparams": {
    "forcecorrectprompt": "Remember to answer with the capital city name.",
    "forcecorrecttimeout": "3000"
  }
}
```

## Recipe 4: Enable Speech + TTS Safely

Use canonical names only:
- `speechIgnoreOutOfGrammarResponses`
- `enableAudioPromptAndFeedback`

```json
{
  "setspec": {
    "audioInputEnabled": "true",
    "enableAudioPromptAndFeedback": "true",
    "audioPromptMode": "feedback",
    "speechIgnoreOutOfGrammarResponses": "true"
  }
}
```

## Validation Checklist Before Upload

- `stimulusfile` name matches the uploaded file exactly.
- Trial types are valid (`d,t,s,m,n,i,f`) where used.
- Audio/speech fields use canonical spellings.
- No secrets embedded in shared docs/examples.
- Package assignment is verified in class context.

## See Also

- [Content Creation and Posting (hub)](Content-Creation-and-Posting)
- [Content Creation Concepts](Content-Creation-Concepts)
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Troubleshooting](Troubleshooting)


