# Quick Start: Content Creation

**Last Updated:** 2026-03-04 | **For:** Teachers & Content Creators

## Start Here

1. Build your first lesson package: [5-Minute Quick Start](#5-minute-quick-start)
2. Complete the teacher assignment flow: [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)

Welcome! This guide will help you create your first MoFaCTS lesson in just a few steps.

---

##  What You Need

To create content for students in MoFaCTS, you need two files:

1. **TDF File** (Training/Tutor Definition File) - A JSON file that defines your lesson structure
2. **Stimulus File** - A JSON file containing your questions and answers

Terminology note: in learner-facing pages this may be called a "lesson." Canonically, a lesson is the uploaded TDF package (TDF + stimulus file + optional assets). See [Glossary](Glossary).

>  **Tip:** The easiest way to start is by downloading an example from your server and modifying it!

---

##  5-Minute Quick Start

### Step 1: Download an Example
Log into your MoFaCTS instance and download a demo TDF package. All demo files are free to download from the Content Upload page.

### Step 2: Understand the Basic Structure

A minimal TDF file looks like this:

```json
{
  "setspec": {
    "lessonname": "My First Lesson",
    "userselect": "true",
    "stimulusfile": "my-questions.json"
  }
}
```

A minimal stimulus file looks like this:

```json
{
  "setspec": {
    "clusters": [
      {
        "stims": [
          {
            "display": {
              "clozeText": "The capital of France is ______."
            },
            "response": {
              "correctResponse": "Paris"
            }
          }
        ]
      }
    ]
  }
}
```

### Step 3: Modify the Content
1. Open the example files in a text editor (VS Code, Notepad++, etc.)
2. Change the lesson name in the TDF file
3. Modify the questions and answers in the stimulus file
4. Save both files

### Step 4: Upload to MoFaCTS
1. Create a ZIP file containing both your TDF and stimulus file
2. Log into MoFaCTS with your teacher/admin account
3. Go to **Content Upload**
4. Click **Upload Package** and select your ZIP file
5. Wait for processing to complete

![Annotated upload workflow](images/workflows/upload-package-annotated.svg)

Annotations:
1. Upload Package button
2. Selected zip package contents (TDF + stimulus + assets)
3. Successful upload confirmation

### Step 5: Test Your Lesson
1. Go to the main dashboard
2. Find your lesson in the list
3. Click **Start** to test it
4. Verify your questions appear correctly
5. Verify media references resolve correctly (audio/image/video if used)
6. Verify one test attempt appears in Data Output

![Annotated practice dashboard workflow](images/workflows/practice-dashboard-annotated.svg)

Annotations:
1. Lesson name row
2. Start/Continue action button
3. Practice statistic columns

---

##  Understanding TDF Files

TDF (Training/Tutor Definition File) files control how your lesson behaves. They use JSON format and have three main parts:

### 1. Setspec (Lesson Settings)
The `setspec` section defines lesson-wide settings:

> Note: This table is a subset of the most common fields. For the complete reference, see [Content Creation Reference Tables](Content-Creation-Reference-Tables).

| Field | Required | Description |
|-------|----------|-------------|
| `lessonname` |  Yes | The full name of your lesson |
| `userselect` |  Yes | Set to `"true"` to show on the main page |
| `stimulusfile` |  Yes | Filename of your questions/answers file |
| `lfparameter` | No | Answer matching strictness (0-1, default 1) |
| `audioInputEnabled` | No | Enable speech recognition |
| `enableAudioPromptAndFeedback` | No | Enable text-to-speech |

**Example:**
```json
{
  "setspec": {
    "lessonname": "Chapter 1: Introduction",
    "userselect": "true",
    "stimulusfile": "chapter1.json",
    "lfparameter": "0.85"
  }
}
```

### 2. Units (Lesson Sections)
Units are the building blocks of your lesson. Each unit can be:
- **Instructions** - Display text with a Continue button
- **Learning Session** - Adaptive practice with the AI algorithm
- **Assessment Session** - Fixed quizzes or tests

**Simple Instruction Example:**
```json
{
  "unitname": "Welcome",
  "unitinstructions": "<p>Welcome to Chapter 1! Click Continue when ready.</p>"
}
```

### 3. Delivery Parameters
Controls how questions are presented and timed.

**Common Parameters:**
> Note: This table is a subset of common delivery parameters. For the complete reference, see [Content Creation Reference Tables](Content-Creation-Reference-Tables).

| Parameter | Description | Example Value |
|-----------|-------------|---------------|
| `drill` | Time limit for answering (ms) | `30000` (30 seconds) |
| `correctprompt` | How long to show "Correct!" (ms) | `1000` (1 second) |
| `reviewstudy` | How long to show answer after wrong (ms) | `6000` (6 seconds) |
| `fontsize` | CSS font size | `3` |

---

##  Understanding Stimulus Files

Stimulus files contain your actual questions, answers, and media.

Semantics:
- A `cluster` is a group of one or more related prompts.
- `stims` is the array of prompt entries within that cluster.
- A single `stim` is one entry in `stims` and contains the `display` and `response` data for one prompt variant.

### Basic Structure
```json
{
  "setspec": {
    "clusters": [
      {
        "stims": [ /* questions go here */ ]
      }
    ]
  }
}
```

### Question Types

#### Fill-in-the-Blank (Cloze)
```json
{
  "display": {
    "clozeText": "The powerhouse of the cell is the ______."
  },
  "response": {
    "correctResponse": "mitochondria"
  }
}
```

#### Image-Based Questions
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

#### Multiple Choice (Button Trial)
Set `buttontrial: "true"` in your unit's delivery params, and:
```json
{
  "display": {
    "text": "What is 2 + 2?"
  },
  "response": {
    "correctResponse": "4",
    "responses": ["3", "4", "5", "6"]
  }
}
```

---

##  Common Settings for New Teachers

### For Spelling-Tolerant Lessons
```json
"deliveryparams": {
  "allowPhoneticMatching": "true",
  "lfparameter": "0.85"
}
```

Media note:
- Use canonical media references produced by package upload/conversion.
- Do not rely on non-canonical filename fallback behavior.

### For Timed Quizzes
```json
"deliveryparams": {
  "drill": "15000",
  "reviewstudy": "3000",
  "correctprompt": "500"
}
```

### For Self-Paced Study
```json
"deliveryparams": {
  "drill": "0",
  "skipstudy": "true",
  "correctprompt": "1000"
}
```

---

##  Next Steps

Now that you understand the basics:

1. **Explore Examples** - Download and study existing TDFs from your server
2. **Read Detailed Docs:**
   - [Full Content Creation Guide](Content-Creation-and-Posting) - All TDF options
   - [Learning Sessions](learningsession-(learning-units)) - Adaptive learning setup
   - [Assessment Sessions](assessmentsession-(assessment-units)) - Creating tests
   - [Stimulus Files](Stimulus-files-(content)) - Advanced media options
3. **Test Thoroughly** - Always test your lessons before assigning to students
4. **Verify Class Context** - Confirm class-selection/sign-in context exposes the lesson to the intended student group
5. **Get Data** - Use [Data Output](Data-Output) to track student performance

---

##  Tips for Success

 **DO:**
- Start simple - get a basic lesson working first
- Test your lessons yourself before assigning
- Use descriptive `unitname` values for tracking
- Set `userselect: "true"` so students can see your lesson
- Include clear instructions in your units
- Validate one real student launch before broad assignment

 **DON'T:**
- Don't forget to upload both TDF and stimulus files together
- Don't use special characters in filenames
- Don't set time limits too short (students need time to think!)
- Don't skip the testing phase
- Don't assume missing media will silently fallback

---

## Troubleshooting

Use the canonical troubleshooting page: [Troubleshooting](Troubleshooting).

---

## See Also

- [Content Creation Reference Tables](Content-Creation-Reference-Tables) - Complete field reference
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow) - Assign to students
- [Trial Types Reference](Trial-Types-Reference) - Understanding d, t, s, m, n, i, f trial types
- [Stimulus Files](Stimulus-files-(content)) - Media and question types
- [Glossary](Glossary) - Canonical terminology



