# Introduction to TutorScript

A SPARC lesson pairs a Tutor Definition File (TDF) with a stimulus file. The TDF selects the lesson page and its study settings. The stimulus file defines what learners are expected to demonstrate, which misconceptions the tutor should recognize, and which teaching policy to use. Both teaching systems use TutorScript to present instruction and record learner responses.

[Plan the KCs](#plan-the-knowledge-components) · [TDF and stimulus file setup](#how-the-tdf-and-stimulus-file-fit-together) · [Regular SPARC example](#complete-example-for-regular-sparc) · [AutoTutor example](#complete-example-for-autotutor-dialogue)

**AutoTutor dialogue.** SPARC recreates the original AutoTutor approach to developing an explanation through conversation. The author poses an opening problem and describes the ideas a good answer should contain, along with plausible misconceptions. The learner answers in their own words. AutoTutor assesses the answer against the full authored rubric and selects a dialogue move. A pump invites the learner to elaborate. A prompt asks for a particular missing contribution. A hint supplies information that helps the learner infer it. An assertion supplies the idea directly. When the learner expresses a misconception, the tutor can address it. Each contribution gives the tutor new evidence about how the explanation is developing.

<p align="center">
  <a href="images/workflows/natural-selection-autotutor.png">
    <img src="images/workflows/natural-selection-autotutor.png" width="537" alt="Three AutoTutor turns on natural selection, with a learner response and a tutor follow-up in each turn">
  </a>
</p>

*Natural Selection.* Across three turns, AutoTutor asks the learner to connect differential reproduction to changes in trait frequency, then to explain how offspring survival affects reproductive success.

**Regular SPARC instruction.** SPARC's newer system follows a similar loop with more conventional instruction. For a selected target, it can present a question alone, precede it with an explanation, or supplement the explanation with a written example or comparison, or with visual support. Each composition can end in a written response, cloze item, multiple-choice question, or true/false judgment. The agent-selected policy favors combinations whose assistance brings expected success near the lesson's instructional threshold. The student-selected policy lets the learner choose from a menu. Either way, the system interprets the answer in light of the question and the support already given, gives feedback, and determines whether to continue the target, repair a misconception, or advance. A language model can assess a response and realize the selected move in words. The instructional policy governs which moves are eligible and how the choice is made.

<p align="center">
  <a href="images/workflows/species-and-speciation.png">
    <img src="images/workflows/species-and-speciation.png" width="537" alt="Two agent-selected SPARC turns on cryptic species and polymorphism, each showing instruction, a fill-in-the-blank answer, and feedback">
  </a>
</p>

*Species and Speciation.* The agent first illustrates cryptic species with two similar-looking frogs, then uses a written example to introduce polymorphism. The learner answers a fill-in-the-blank question and receives feedback in each turn.

## Plan the knowledge components

Start with the lesson source, the intended learners, and what they should be able to do after instruction. Write each expectation as a teachable claim or skill with observable success evidence. A worked example can show where a KC is used. Give the example its own KC only when learning that particular case is an objective.

For confidence intervals, “Explain what a 95% confidence level means across repeated samples” tests the relation between repeated intervals and a fixed population mean. “Select which claims about repeated sampling are justified and explain the assumptions” adds a demand to discriminate across cases. The first can be a `model` target. The second can be `model-rule` when both discrimination and rationale are intended.

For categorized instruction, assign each expectation and misconception one of the seven KLI categories. Classify a misconception by the knowledge needed to correct it. In the example below, a learner who assigns 95% probability to a fixed mean lying inside one computed interval needs to understand repeated-sampling coverage. A learner who never expresses that idea supplies no direct evidence for the misconception. Choose the response format by the evidence you need. Selecting an explanation demonstrates recognition. Asking for the explanation in the learner’s own words tests whether they can produce it.

[KLI category table](SPARC#knowledge-component-categories) · [KLI runtime prompt blocks](TutorScript-Syntax-Reference#kli-category-prompts)

## How the TDF and stimulus file fit together

1. **Link the files.** Set the TDF’s `tutor.setspec.stimulusfile` to the name of the stimulus file in the ZIP.
2. **Select the page.** Put the same ID in the TDF’s `tutor.unit[].sparcsession.pageId` and the stimulus file’s `setspec.sparcPages[].pageId`.
3. **Map the KCs.** Add one entry to `setspec.clusters` for each KC. Use the same `clusterKC` in the cluster, its stimulus, the page’s `display.clusterTargets` entry, and the expectation. The `clusterIndex` in the mapping is the cluster’s position counting from zero. Update the mappings if the cluster order changes.
4. **Write the rubric.** Under `display.autoTutorTargets`, give each expectation its KC identity and assessable content. Give each misconception its own stable ID and a specific incorrect claim.
5. **Set the policy.** Use `display.instructionalController` to select agent-chosen instruction, student-chosen instruction, or AutoTutor dialogue. For regular SPARC, set the lesson topic in `dialogue.source`. For AutoTutor, write the opening problem.
6. **Choose a starting KC if needed.** For regular SPARC, set the TDF’s `sparcsession.startingKC` to an expectation’s exact `clusterKC`. With the field omitted, SPARC starts at the most central expectation.

The TDF selects KCs through the chosen page and can name the starting KC. Write the KC definitions in the stimulus file. For example, `wiki.confidence.kc.coverage` is both the starting KC in the TDF and the second cluster in the confidence-interval stimulus file below. The page maps that cluster at index `1` and uses the same identity in the coverage expectation.

Use the dialogue layout and input controls in the examples as a template. Keep their IDs when adapting the content. SPARC supplies the productions for the selected policy. [Dialogue settings](AutoTutor-Sessions#dialogue-settings)

## Complete example for regular SPARC

This two-KC version of the confidence-interval lesson starts with long-run coverage. The second KC concerns the assumptions of repeated sampling. The rubric distinguishes coverage from the mistaken claim about a single realized interval. With the agent-selected policy, SPARC selects the instruction and response format. To let the learner choose, set the policy ID to `dynamic-instruction-student-v2`. If you need both versions for a study, give each lesson a distinct name and upload it separately. [Categorized instruction, question formats, and support](TutorScript-Syntax-Reference#categorized-sparc-prompts)

<details>
<summary><code>wiki-confidence_TDF.json</code></summary>

~~~json
{
  "tutor": {
    "setspec": {
      "lessonname": "Complete example for regular SPARC",
      "name": "wiki-confidence",
      "stimulusfile": "wiki-confidence_stims.json",
      "userselect": "false"
    },
    "unit": [
      {
        "unitname": "Confidence Interval (agent-selected)",
        "sparcsession": {
          "pageId": "wiki-confidence",
          "startingKC": "wiki.confidence.kc.coverage"
        }
      }
    ]
  }
}
~~~

</details>

<details>
<summary><code>wiki-confidence_stims.json</code></summary>

~~~json
{
  "setspec": {
    "clusters": [
      {
        "clusterKC": "wiki.confidence.kc.assumptions",
        "stims": [
          {
            "clusterKC": "wiki.confidence.kc.assumptions",
            "text": "Repeated-sampling interpretation assumes random samples and the same interval-construction method across repetitions."
          }
        ]
      },
      {
        "clusterKC": "wiki.confidence.kc.coverage",
        "stims": [
          {
            "clusterKC": "wiki.confidence.kc.coverage",
            "text": "The confidence level describes the long-run proportion of constructed intervals that contain the true population mean."
          }
        ]
      }
    ],
    "sparcPages": [
      {
        "pageId": "wiki-confidence",
        "display": {
          "type": "sparc",
          "schema": "tutorscript-sparc/2.0",
          "unitType": "sparc-autotutor-dialogue",
          "layout": {
            "layoutMode": "document",
            "scrollAxis": "vertical",
            "visualPreset": "practice-panel",
            "density": "comfortable"
          },
          "instructionalController": {
            "adapterId": "sparc-autotutor-v1",
            "policyId": "dynamic-instruction-agent-v2",
            "policyVersion": 1
          },
          "nodes": [
            {
              "id": "dialogue-thread",
              "nodeType": "group",
              "groupType": "dialogue-thread",
              "children": []
            },
            {
              "id": "learner-response-input",
              "nodeType": "atomic",
              "atomType": "text-input",
              "label": "Response",
              "readOnly": true
            },
            {
              "id": "learner-response-submit",
              "nodeType": "atomic",
              "atomType": "button",
              "label": "Submit",
              "value": "submit",
              "readOnly": true
            }
          ],
          "clusterTargets": [
            {
              "clusterIndex": 0,
              "clusterKC": "wiki.confidence.kc.assumptions"
            },
            {
              "clusterIndex": 1,
              "clusterKC": "wiki.confidence.kc.coverage"
            }
          ],
          "workingMemoryFacts": [
            {
              "factType": "dialogue.source",
              "slots": {
                "topic": "Confidence intervals"
              }
            }
          ],
          "autoTutorTargets": {
            "expectations": [
              {
                "clusterKC": "wiki.confidence.kc.assumptions",
                "text": "Repeated-sampling interpretation assumes random samples and the same interval-construction method across repetitions.",
                "category": "model-rule"
              },
              {
                "clusterKC": "wiki.confidence.kc.coverage",
                "text": "The confidence level describes the long-run proportion of constructed intervals that contain the true population mean.",
                "category": "model"
              }
            ],
            "misconceptions": [
              {
                "id": "M1",
                "text": "There is a 95% probability that the true mean lies inside this specific interval.",
                "category": "model"
              }
            ]
          }
        }
      }
    ]
  }
}
~~~

</details>

## Complete example for AutoTutor dialogue

This two-KC version of the Natural Selection lesson asks learners to explain a change in trait frequency. The authored problem introduces the case. The expectations describe the evidence AutoTutor should look for across a learner’s explanation. Progressive scaffolding can use these targets without a KLI category. The opening problem belongs in the stimulus file’s `opening-tutor-message`; subsequent dialogue moves use the selected policy’s prompts. [AutoTutor runtime prompts](TutorScript-Syntax-Reference#autotutor-dialogue-prompts)

<details>
<summary><code>wiki-natural-selection_TDF.json</code></summary>

~~~json
{
  "tutor": {
    "setspec": {
      "lessonname": "Complete example for AutoTutor dialogue",
      "name": "wiki-natural-selection",
      "stimulusfile": "wiki-natural-selection_stims.json",
      "userselect": "false"
    },
    "unit": [
      {
        "unitname": "Natural Selection SPARC Autotutor (working demo)",
        "sparcsession": {
          "pageId": "wiki-natural-selection"
        }
      }
    ]
  }
}
~~~

</details>

<details>
<summary><code>wiki-natural-selection_stims.json</code></summary>

~~~json
{
  "setspec": {
    "clusters": [
      {
        "clusterKC": "wiki.selection.kc.offspring",
        "stims": [
          {
            "clusterKC": "wiki.selection.kc.offspring",
            "text": "Individuals with traits better suited to the environment leave more surviving offspring."
          }
        ]
      },
      {
        "clusterKC": "wiki.selection.kc.frequency",
        "stims": [
          {
            "clusterKC": "wiki.selection.kc.frequency",
            "text": "Over generations, the advantageous heritable trait or allele becomes more common in the population."
          }
        ]
      }
    ],
    "sparcPages": [
      {
        "pageId": "wiki-natural-selection",
        "display": {
          "type": "sparc",
          "schema": "tutorscript-sparc/2.0",
          "unitType": "sparc-autotutor-dialogue",
          "layout": {
            "layoutMode": "document",
            "scrollAxis": "vertical",
            "visualPreset": "practice-panel",
            "density": "comfortable"
          },
          "instructionalController": {
            "adapterId": "sparc-autotutor-v1",
            "policyId": "progressive-scaffolding-v1",
            "policyVersion": 1
          },
          "nodes": [
            {
              "id": "dialogue-thread",
              "nodeType": "group",
              "groupType": "dialogue-thread",
              "children": [
                {
                  "id": "opening-tutor-message",
                  "nodeType": "atomic",
                  "atomType": "dialogue-utterance",
                  "speaker": "tutor",
                  "value": "A population varies in a trait before selection begins. Individuals with that trait are more likely to survive and leave offspring under current conditions. How would natural selection explain how that trait's frequency changes across generations?",
                  "clusterIndices": [
                    0,
                    1
                  ]
                }
              ]
            },
            {
              "id": "learner-response-input",
              "nodeType": "atomic",
              "atomType": "text-input",
              "label": "Response"
            },
            {
              "id": "learner-response-submit",
              "nodeType": "atomic",
              "atomType": "button",
              "label": "Submit",
              "value": "submit"
            }
          ],
          "clusterTargets": [
            {
              "clusterIndex": 0,
              "clusterKC": "wiki.selection.kc.offspring"
            },
            {
              "clusterIndex": 1,
              "clusterKC": "wiki.selection.kc.frequency"
            }
          ],
          "autoTutorTargets": {
            "expectations": [
              {
                "clusterKC": "wiki.selection.kc.offspring",
                "text": "Individuals with traits better suited to the environment leave more surviving offspring."
              },
              {
                "clusterKC": "wiki.selection.kc.frequency",
                "text": "Over generations, the advantageous heritable trait or allele becomes more common in the population."
              }
            ],
            "misconceptions": [
              {
                "id": "M2",
                "text": "Natural selection is only about which individuals survive, not whether they reproduce."
              }
            ]
          }
        }
      }
    ]
  }
}
~~~

</details>

## Upload and pilot the lesson

1. Save the TDF and stimulus JSON using the filenames shown above and put both in one ZIP. Upload each example as a separate lesson under **Content**. [Upload and test a lesson](Quick-Start-Content-Creation#create-and-test-a-lesson)
2. Configure the OpenRouter key and model for the environment where the lesson will run. A package with multiple distinct expectation KCs also needs an applicable uploader key to compute KC relationships during upload. [OpenRouter setup and key selection](AutoTutor-Sessions#openrouter-configuration)
3. Launch the lesson and verify the opening. For regular SPARC, check that the first target matches `startingKC` and that the expected agent or learner controls appear. For AutoTutor, check the authored opening problem and that follow-up moves pursue the intended expectations.
4. Pilot a complete answer, an incomplete answer, and an answer that actually expresses a listed misconception. Review how the tutor uses each as evidence, which support it gives, and what the learner sees after resuming. If the study needs an independent outcome, plan it separately from the tutor’s progress measure. [Assessment and feedback](SPARC-Instructional-Cycle-Specification#assessment-and-feedback)

## See how the lesson runs

The full confidence-interval lesson contains seven KCs and three misconceptions. The worked turns in the figure show how SPARC chooses a target, presents different response formats, and uses the answer to give feedback.

<details>
<summary>View the instructional cycle and three confidence-interval turns</summary>

![TutorScript instructional cycle and three worked confidence-interval examples](images/workflows/tutorscript-instructional-cycle.svg)

</details>

[SPARC instructional cycle](SPARC-Instructional-Cycle-Specification) · [TutorScript syntax and prompt reference](TutorScript-Syntax-Reference)
