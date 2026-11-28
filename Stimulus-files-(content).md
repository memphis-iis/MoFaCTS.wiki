# Stimulus Files (Content)

A stimulus file supplies the questions, answers, media, and instructional documents used by a lesson. The TDF defines the unit sequence and selects this file through `tutor.setspec.stimulusfile`. Start with [Create and test a lesson](Quick-Start-Content-Creation) for the packaging workflow, or use the [stimulus schema](https://github.com/memphis-iis/MoFaCTS/blob/main/mofacts/public/stimSchema.json) for exact validation.

## setspec

Ordinary item content lives in `setspec.clusters`. A cluster groups related `stims`, which may offer different prompts for the same answer. Give each cluster selected for practice at least one usable item. Display-only lessons can use `"clusters": []`. Learning and assessment units select cluster indices through their own configuration; for example, `0-5` selects the first six clusters. Learning sessions can use the items within those clusters, while assessment configuration specifies its fixed sequence.

Place a shared concept identifier on the cluster as `clusterKC` when you intend two lessons in the same course to share model evidence. Cluster position still selects the authored items. See [Shared model evidence across course lessons](Learning-Algorithms-Reference#shared-model-evidence-across-course-lessons) for the applicable lesson and course boundaries.

SPARC documents live in `setspec.sparcPages` and are selected by a unit's `sparcsession.pageId`. AutoTutor dialogue uses a SPARC document and its controller, as described under [SPARC pages](#sparc-pages). New H5P display configuration is rejected.

The optional stimulus `parameter` field holds comma-separated item parameters. Its second value can supply the item-specific threshold. Use [Selection policy](Learning-Algorithms-Reference#2-selection-policy) for the delivery setting, precedence, and limits of distance selection. The registry also declares `optimalProb` on the stimulus, but the current distance selector reads the delivery value and `parameter`.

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

Place optional `alternateDisplays` beside `display` on an item. The runtime can sample those variants along with the primary display while keeping the same answer. Supply every display field the alternate needs. For variants with distinct answers, give each its own item instead.

### Media reference rules

Include local media in the lesson package and use the references produced by upload or conversion. References must resolve within the assigned lesson and stimulus-set scope, including condition families. Unresolved media produces an explicit error; the runtime does not infer a replacement from a similar filename. `/dynamic-assets/<assetId>` is a bearer-link route only for assets explicitly marked public by the upload/export flow.

For shared media, reference the same file in each item's `display`. The schema lists `imageStimulus`, `audioStimulus`, and `videoStimulus` at cluster level, but the current upload and card paths use item display references.

When prompt media requires credit, provide `display.attribution` so the learner can see its linked source caption. Before assignment, test a representative image, audio file, and video if those media appear in the lesson.

### Prompt image attribution

Use `display.attribution` for prompt media that requires creator/source/license credit. This fragment assumes the lesson package contains the map under the filename `india-region.svg`. [Original map and license](https://commons.wikimedia.org/wiki/File:India_in_its_region_(undisputed).svg)

```json
{
  "display": {
    "imgSrc": "india-region.svg",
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

Give the item one correct answer and list the other choices in `response.incorrectResponses`. A nonempty distractor list enables buttons for that item even in a unit that otherwise uses typed answers. Use `buttontrial: "true"` on the unit when you intend every trial to use buttons, and provide choices for each trial.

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

For stimulus-specific choices, MoFaCTS adds the displayed correct answer to the distractors. Unit-level `buttonOptions`, when populated, supplies the complete list and takes precedence. If `falseAnswerLimit` is also set, the current builder can drop a correct answer at the first position in that unit-level list. Use stimulus-specific distractors when capping choices and check the rendered answer options before assigning the lesson. [Delivery settings](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls)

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

This is a structural example. Empty nodes and rules do not make a runnable exercise. Fill the document using the [TutorScript language](TutorScript-Syntax-Reference#language-reference) or [visual editor](Quick-Start-Content-Creation#editing-a-sparc-document).

`sparcsession.pageId` is required when the stimulus file contains multiple pages. The enclosing page's `pageId` is its authored identity; runtime derives the state `pageKey`. Keep page and node identities stable for saved attempts.

Standalone SPARC derives model references from the selected page's `clusterIndex`/`clusterIndices` attachments and model-practice effects. A separate SPARC `clusterlist` does not define those references. Shared model history informs practice estimates, while SPARC document events reconstruct interface state. See [Model references and progress display](TutorScript-Syntax-Reference#model-references-and-progress-display) for the exact mapping.

AutoTutor pages use `unitType: "sparc-autotutor-dialogue"` and a selected `instructionalController`. The runtime supplies their productions; do not include an authored `productionRules` array. [AutoTutor Sessions](AutoTutor-Sessions) explains the learning targets and dialogue setup.

## Creating stimulus content

Use the [shared creation options](Quick-Start-Content-Creation#other-ways-to-create-content) for manual or assisted authoring and [import workflows](Quick-Start-Content-Creation#import-formats-and-media) for existing materials. Review the generated stimulus file, answer mapping, and media before assignment.

## Images

Button options with recognized image filename extensions can render as images. The correct option's image can appear in incorrect-answer feedback when the feedback settings allow it. Package and test the image choices under the owning lesson's [media rules](#media-reference-rules).

## Answer alternatives and displayed feedback

For an ordinary short answer, separate accepted alternatives with `|`, as in `carbon dioxide|CO2`. Put the answer you want feedback to show first. The matcher applies the lesson's case and accent settings. Speech grammar expands authored alternatives and normalizes punctuation for lookup. Keep numerical distinctions explicit when authoring speech answers.

To accept near spellings, set a positive `tutor.setspec.lfparameter`. The match score is `1 − edit distance / longer normalized length`. A score at least as high as the threshold counts as correct and shows close-answer feedback. For example, `practic` has a score of `0.875` against `practice` and passes a threshold of `0.85`. [Delivery controls](Content-Creation-Reference-Tables#timing-scheduling-and-answer-controls) also let the author reject near matches that are exact answers to other items and enable phonetic matching.

For response-specific feedback, set `deliverySettings.branchingEnabled` to `"true"`. An answer such as `Mars~Correct, it is Mars;Venus~Venus is closer to the Sun` defines ordered `pattern~feedback` branches. The first matching branch supplies its feedback. Only the first branch counts as correct. Branch patterns can use regular expressions. For regex matching, anchor a pattern such as `^mars$` to require a full response. Test branches with correct, incorrect, and near-match inputs before using them in a study.

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation) - Beginner-friendly guide
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - TDF field reference
- [Learning Sessions](learningsession-(learning-units)) - Adaptive learning configuration
- [Assessment Sessions](assessmentsession-(assessment-units)) - Tests and quizzes
- [AutoTutor Sessions](AutoTutor-Sessions) - Conversational tutoring scripts
