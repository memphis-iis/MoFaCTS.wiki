# Stimulus Files (Content)

**Last Updated:** 2026-03-04 | **For:** Teachers & Content Creators | **Level:** Intermediate

>  **New to content creation?** Start with the [Quick Start Guide](Quick-Start-Content-Creation) for a beginner-friendly introduction!

---

##  Overview

**Stimulus files** contain the actual questions, answers, and media for your MoFaCTS lessons. They work in conjunction with TDF files to create complete learning experiences.

Stimulus format/schema reference is available [here](https://github.com/memphis-iis/mofacts/blob/main/svelte-app/mofacts/public/stimSchema.json)

---

As can be seen in this example, there is an array of parameters associated with each stimulus. The second value is reserved as an item individualized optimal difficulty threshold. optimalThreshold in deliveryparams overrides this.

## setspec

Stimulus files should be generated using the format of one of the example files. "stims" field indicates a cluster of related stimuli (1 or more). A selection of clusters of items are specified as the "clusterlist", e.g., 0-5 to specify the first 6 groups. All items of each cluster are used for learningsessions and may be specified in the sequence for assessment sessions.

### Supported display tags are
* clozeText - clozeText only matters for partial answers when hints present
* text - html supported
* audioSrc
* imgSrc
* videoSrc

### Media reference rules

1. Use canonical media references produced by package upload/conversion.
2. Do not rely on legacy/non-canonical filename fallbacks.
3. Keep media references scoped to the correct package/content set.
4. If a referenced media asset is unresolved, runtime can hard-fail instead of continuing with missing media.

Example of 2 stimuli clusters, one cloze (but essentially just text) and one image based.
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

## Using the Content Generation

For content generation, our cloze generation algorithm can be used to make content from text. Enter the text, indicate the compression level (amount of sentences chosen for cloze items), and you will be emailed when the content is generated. This is another way to produce example files, but only produces examples of the cloze type.

**See:** [Admin Reference - Content Generation](Admin-Reference#content-generation) for details on using this feature.

## Images
In button trials where `responseType == "image"` the responses are interpreted as image paths and feedback is presented as an image.

## Authoring validation checklist

1. Each referenced media key resolves to an uploaded asset.
2. Audio/image/video references are consistent across TDF and stimulus content.
3. Condition-root and subcondition variants reference assets available in their package scope.
4. A test launch verifies at least one representative item per media type.

---

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation) - Beginner-friendly guide
- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - TDF field reference
- [Learning Sessions](learningsession-(learning-units)) - Adaptive learning configuration
- [Assessment Sessions](assessmentsession-(assessment-units)) - Tests and quizzes


