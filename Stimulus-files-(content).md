# Stimulus Files (Content)

A stimulus file supplies the questions, answers, media, and instructional documents used by a lesson. The TDF defines the unit sequence and selects this file through `tutor.setspec.stimulusfile`. Start with [Create and test a lesson](Quick-Start-Content-Creation) for the packaging workflow, or use the [stimulus schema](https://github.com/memphis-iis/MoFaCTS/blob/main/mofacts/public/stimSchema.json) for exact validation.

## setspec

Ordinary item content lives in `setspec.clusters`. Each cluster contains one or more related `stims`, which may offer different prompts for the same answer. Learning and assessment units select cluster indices through their own configuration; for example, `0-5` selects the first six clusters. Learning sessions can use the items within those clusters, while assessment configuration specifies its fixed sequence.

SPARC documents live in `setspec.sparcPages` and are selected by a unit's `sparcsession.pageId`. AutoTutor dialogue uses a SPARC document and its controller, as described under [SPARC pages](#sparc-pages). New H5P display configuration is rejected.

The optional stimulus `parameter` field holds comma-separated item parameters. Its second value is reserved for the item's individualized optimal-difficulty threshold. A valid `deliverySettings.optimalThreshold` strictly between 0 and 1 takes precedence during selection.

### Display fields

| Field | Meaning |
| --- | --- |
| `text` | Main prompt text, with supported HTML formatting |
| `clozeText` | Cloze sentence or prompt text |
| `clozeStimulus` | Alternate cloze prompt field used when `clozeText` is absent; put the scored answer in `response.correctResponse` |
| `audioSrc` | Prompt audio reference |
| `imgSrc` | Prompt image reference |
| `videoSrc` | Prompt video reference |
| `attribution` | Creator, source, and license metadata for prompt media |

### Media reference rules

Include local media in the lesson package and use the references produced by upload or conversion. References must resolve within the assigned lesson and stimulus-set scope, including condition families. Unresolved media produces an explicit error; the runtime does not infer a replacement from a similar filename. `/dynamic-assets/<assetId>` is a bearer-link route only for assets explicitly marked public by the upload/export flow.

When prompt media requires credit, provide `display.attribution` so the learner can see its linked source caption. Before assignment, test a representative image, audio file, and video if those media appear in the lesson.

### Prompt image attribution

Use `display.attribution` for prompt media that requires creator/source/license credit.

```json
{
  "display": {
    "imgSrc": "https://upload.wikimedia.org/wikipedia/commons/2/2c/India_in_its_region_%28undisputed%29.svg",
    "attribution": {
      "creatorName": "TUBS",
      "sourceName": "Wikimedia Commons",
      "sourceUrl": "https://commons.wikimedia.org/wiki/File:India_in_its_region_(undisputed).svg",
      "licenseName": "CC BY-SA 3.0",
      "licenseUrl": "https://creativecommons.org/licenses/by-sa/3.0/"
    }
  }
}
```

MoFaCTS renders the visible caption from `creatorName`, `sourceName`, and `licenseName`. The caption links to `sourceUrl`.

The following example contains three clusters. Each has an image prompt and a text prompt for the same answer. The image filenames refer to files included in the package.
```json
{
  "setspec": {
    "clusters": [
      {
        "stims": [
          {
            "display": {
              "imgSrc": "Masala-dosa-WS.jpg"
            },
            "response": {
              "correctResponse": "Masala Dosa"
            }
          },
          {
            "display": {
              "clozeText": "Thin crispy pancake made from fermented rice and lentils, filled with spiced potato mixture"
            },
            "response": {
              "correctResponse": "Masala Dosa"
            }
          }
        ]
      },
      {
        "stims": [
          {
            "display": {
              "imgSrc": "Idli-chuntey-WS.jpg"
            },
            "response": {
              "correctResponse": "Idli"
            }
          },
          {
            "display": {
              "clozeText": "Steamed cake made from fermented rice and black lentils"
            },
            "response": {
              "correctResponse": "Idli"
            }
          }
        ]
      },
      {
        "stims": [
          {
            "display": {
              "imgSrc": "Khatta-vada-WS.jpg"
            },
            "response": {
              "correctResponse": "Vada"
            }
          },
          {
            "display": {
              "clozeText": "Deep-fried snack made from lentil or flour dough"
            },
            "response": {
              "correctResponse": "Vada"
            }
          }
       ]}
    ]
  }
}
```

## Prompt examples

### Fill-in-the-Blank

```json
{
  "display": {
    "clozeText": "Cells use ______ to produce much of their ATP."
  },
  "response": {
    "correctResponse": "mitochondria"
  }
}
```

### Image-Based

```json
{
  "display": {
    "imgSrc": "heart-diagram.jpg"
  },
  "response": {
    "correctResponse": "aorta"
  }
}
```

### Multiple Choice

Set `buttontrial: "true"` in the unit, provide the correct answer, and list the other choices in `response.incorrectResponses`:

```json
{
  "display": {
    "text": "What is 2 + 2?"
  },
  "response": {
    "correctResponse": "4",
    "incorrectResponses": ["3", "5", "6"]
  }
}
```

## SPARC pages

A SPARC unit selects a document by `pageId`:

```json
{
  "unitname": "History Practice",
  "sparcsession": {
    "pageId": "sparc-history-practice",
    "unitMode": "distance"
  }
}
```

The selected page appears once in the stimulus file:

```json
{
  "setspec": {
    "sparcPages": [{
      "pageId": "sparc-history-practice",
      "display": {
        "schema": "tutorscript-sparc/2.0",
        "unitType": "sparc-progressive-chapter",
        "nodes": [],
        "behavior": {},
        "productionRules": []
      }
    }]
  }
}
```

This is a structural example. Empty nodes and rules do not make a runnable exercise. Fill the document using the [TutorScript language](Introduction-to-TutorScript#language-reference) or [visual editor](Quick-Start-Content-Creation#editing-a-sparc-document).

`sparcsession.pageId` is required when the stimulus file contains multiple pages. The enclosing page's `pageId` is its authored identity; runtime derives the state `pageKey`. Keep page and node identities stable for saved attempts.

Standalone SPARC derives model references from the selected page's `clusterIndex`/`clusterIndices` attachments and model-practice effects. A separate SPARC `clusterlist` does not define those references. Shared model history informs practice estimates, while SPARC document events reconstruct interface state. See [Model references and progress display](Introduction-to-TutorScript#model-references-and-progress-display) for the exact mapping.

AutoTutor pages use `unitType: "sparc-autotutor-dialogue"` and a selected `instructionalController`. The runtime supplies their productions; do not include an authored `productionRules` array. [AutoTutor Sessions](AutoTutor-Sessions) explains the learning targets and dialogue setup.

## Creating stimulus content

Use the guided manual creator for explicit prompts and answers, AI Content Creator for assisted text or image pairs, or the Anki/Canvas importers for existing materials. Review the generated stimulus file, answer mapping, and media before assignment. The administrative cloze-generation tool is a separate text-processing workflow.

For the authoring steps and review controls, see [AI-assisted creation](Quick-Start-Content-Creation#ai-assisted-creation).

## Images
In button trials where `responseType == "image"` the responses are interpreted as image paths and feedback is presented as an image.

## Answer alternatives and displayed feedback

For ordinary practice answers that use pipe-separated alternatives, put the learner-facing answer first. The answer matcher can accept the alternatives, while the displayed correct answer uses the first form rather than exposing the complete alternative string. Speech grammar expands authored alternatives and normalizes punctuation for lookup. Keep numerical distinctions explicit when authoring speech answers.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation) - Beginner-friendly guide
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - TDF field reference
- [Learning Sessions](learningsession-(learning-units)) - Adaptive learning configuration
- [Assessment Sessions](assessmentsession-(assessment-units)) - Tests and quizzes
- [AutoTutor Sessions](AutoTutor-Sessions) - Conversational tutoring scripts
