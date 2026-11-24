# Welcome to MoFaCTS

**Last Updated:** 2026-10-09

MoFaCTS, the Mobile Fact and Concept Training System, is a web-based adaptive learning system for practice, assessment, and research. It supports adaptive practice through cognitive memory models, Tutor Definition Files (TDFs), multiple stimulus types, and response modalities including multiple choice, fill-in-the-blank, and speech-recognition-based responses.

![MoFaCTS home main menu](images/screenshots/04-home-main-menu.png)

## SPARC

The [SPARC project overview](SPARC) introduces the project’s approach to studying instruction. See [knowledge component categories](SPARC#knowledge-component-categories) for learning goals and the [instructional cycle](SPARC-Instructional-Cycle-Specification) for how a lesson uses learner evidence.

## Start Here

### Students

Student pages focus on signing in, finding assigned work, practicing, and getting basic help. They do not require deployment, source-code, or schema knowledge.

- [Student Overview](Student-Overview)
- [FAQ](FAQ)
- [Profile and Account Menu](Profile-and-Account-Menu)
- [Blocks practice mode](Blocks-practice-mode)

### Teachers and Content Authors

Teacher pages focus on classes, assignments, lesson creation, testing, troubleshooting, and basic exports. Advanced schema references are linked only when they support authoring work.

- [Teacher: First Hour](Teacher-First-Hour)
- [Quick Start: Content Creation](Quick-Start-Content-Creation)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Anki Import Guide](Anki-Import-Guide)
- [Content Creation Reference Tables](Content-Creation-Reference-Tables)
- [Data Output](Data-Output)

Advanced authoring:

MoFaCTS unit types include learning sessions, assessment sessions, video sessions, SPARC sessions (including AutoTutor dialogue), gaze calibration, and standalone instruction units. Unit-level instructions can also be attached to learning, assessment, video, or SPARC units. The original standalone AutoTutor runtime is removed.

- [Introduction to TutorScript](Introduction-to-TutorScript)
- [Learning Sessions](learningsession-(learning-units))
- [Assessment Sessions](assessmentsession-(assessment-units))
- [Video Units and Adaptive Logic](videosession-(video-units-and-adaptive-logic))
- [AutoTutor Sessions](AutoTutor-Sessions)
- [Stimulus Files](Stimulus-files-(content))
- [Audio and Speech Settings](Audio-and-Speech-Settings)

### Experimenters and Researchers

Researcher pages explain reproducible study configuration, routes, schema concepts, data output, privacy/IRB/FERPA planning, and adaptive logic without assuming source-code access.

- [Researcher Guide](Researcher-Guide)
- [Data Output](Data-Output)
- [Data Privacy, IRB, and FERPA Notes](Data-Privacy-IRB-FERPA-Notes)
- [Experiment Routes](Experiment-Routes)
- [TDF field tables](Content-Creation-Reference-Tables)
- [Gaze tracking prototype](Gaze-Tracking-Prototype) — local visual prototype; gaze data are not recorded.
- [Learning Algorithms Reference](Learning-Algorithms-Reference)
- [Video Units and Adaptive Logic](videosession-(video-units-and-adaptive-logic))
- [AutoTutor Sessions](AutoTutor-Sessions)

### Administrators and Deployers

Administrator pages cover deployment, runtime settings, operational validation, security posture, backups, and site-level help configuration.

- [Deployment Guide](Deployment-Guide)
- [Security Audit Operations](Security-Audit-Operations)
- [Remote Install](Remote-Install)
- [Settings-json Reference](Settings-json-Reference)
- [Admin Reference](Admin-Reference)
- [Custom Help Page Setup](Custom-Help-Page-Setup)
- [Troubleshooting](Troubleshooting)

### Developers

Developer pages assume code access and local development workflows. They are not normal student, teacher, or researcher reading paths.

- [Local Install](Local-Install)
- [Developer Reference Guide](Developer-Reference-Guide)
- [Deployment Guide](Deployment-Guide)
- [Settings-json Reference](Settings-json-Reference)
- [Learning Algorithms Reference](Learning-Algorithms-Reference)
- [Introduction to TutorScript](Introduction-to-TutorScript)
- [AutoTutor Sessions](AutoTutor-Sessions)

## Need Help

1. Use [Troubleshooting](Troubleshooting).
2. Use [Glossary](Glossary) for terminology.
3. Open an issue: [GitHub Issues](https://github.com/memphis-iis/mofacts/issues).
