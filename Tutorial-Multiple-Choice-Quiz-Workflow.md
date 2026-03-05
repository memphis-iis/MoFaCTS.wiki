# Tutorial: Build a Multiple-Choice Quiz

**Last Updated:** 2026-03-04 | **For:** Teachers and content creators | **Level:** Beginner to Intermediate

## Goal

Create, upload, assign, and validate a multiple-choice lesson from scratch.

## Prerequisites

- Access to teacher/admin account
- A text editor
- Basic JSON familiarity

## Steps

1. Create a TDF with one assessment unit and `buttontrial: "true"`.
2. Create a stimulus file with `response.responses` arrays for each item.
3. Zip TDF + stimulus file (+ optional assets).
4. Upload from Content Upload.
5. Assign to class/section.
6. Verify student dashboard shows Start/Continue.
7. Run a short test attempt and confirm data export rows appear.

## Minimal TDF example

```json
{
  "setspec": {
    "lessonname": "MCQ Demo",
    "userselect": "true",
    "stimulusfile": "mcq-demo.json"
  },
  "unit": [
    {
      "unitname": "Quiz",
      "buttontrial": "true",
      "assessmentsession": {
        "clusterlist": "0-2",
        "conditiontemplatesbygroup": {
          "groupnames": "A",
          "clustersrepeated": "1",
          "templatesrepeated": "3",
          "group": ["0,b,t,0 0,b,t,0 0,b,t,0"]
        },
        "initialpositions": "A_1 A_2 A_3"
      }
    }
  ]
}
```

## Minimal stimulus example

```json
{
  "setspec": {
    "clusters": [
      {
        "stims": [
          {
            "display": { "text": "What is 2 + 2?" },
            "response": {
              "correctResponse": "4",
              "responses": ["2", "3", "4", "5"]
            }
          }
        ]
      }
    ]
  }
}
```

## Validation checklist

- Questions render as buttons
- Correct answer scoring works
- Assignment visible to intended class
- Export includes attempts

## See Also

- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Trial Types Reference](Trial-Types-Reference)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Data Output](Data-Output)
- [Troubleshooting](Troubleshooting)


