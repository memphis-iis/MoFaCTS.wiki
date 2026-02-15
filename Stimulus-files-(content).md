# Stimulus Files (Content)

**Last Updated:** 2025-01-12 | **For:** Teachers & Content Creators | **Level:** Intermediate

> 💡 **New to content creation?** Start with the [Quick Start Guide](Quick-Start-Content-Creation) for a beginner-friendly introduction!

---

## 📋 Overview

**Stimulus files** contain the actual questions, answers, and media for your MoFaCTS lessons. They work in conjunction with TDF files to create complete learning experiences.

An example stimulus file can be found [here](https://github.com/memphis-iis/mofacts/blob/main/mofacts/private/stims/exampleStim.json)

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

Example of 2 stimuli clusters, one cloze (but essentially just text) and one image based.
```json
{{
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
}}
```

## Using the Content Generation

For content generation, our cloze generation algorithm can be used to make content from text. Enter the text, indicate the compression level (amount of sentences chosen for cloze items), and you will be emailed when the content is generated. This is another way to produce example files, but only produces examples of the cloze type.

**See:** [Admin Reference - Content Generation](Admin-Reference#content-generation) for details on using this feature.

## Images
In button trials where `responseType == "image"` the responses are interpreted as image paths and feedback is presented as an image.

---

## 📚 See Also

- **[Quick Start: Content Creation](Quick-Start-Content-Creation)** - Beginner-friendly guide
- **[Content Creation Overview](Content-Creation-and-Posting)** - Complete TDF reference
- **[Learning Sessions](learningsession-(learning-units))** - Adaptive learning configuration
- **[Assessment Sessions](assessmentsession-(assessment-units))** - Tests and quizzes
- **[Audio & Speech Settings](Audio-and-Speech-Settings)** - Speech and prompt settings
- **[Settings.json Reference](Settings-json-Reference)** - Runtime configuration reference
- **[Troubleshooting](Troubleshooting)** - Canonical issue triage
- **[FAQ](FAQ)** - Common questions and troubleshooting

---

**Questions?** Check the [FAQ](FAQ) or report issues on [GitHub](https://github.com/memphis-iis/mofacts/issues).
