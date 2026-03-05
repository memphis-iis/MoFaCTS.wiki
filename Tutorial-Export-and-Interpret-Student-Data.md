# Tutorial: Export and Interpret Student Data

**Last Updated:** 2026-03-04 | **For:** Teachers and researchers | **Level:** Intermediate

## Goal

Export learner data and answer common operational questions.

## Workflow

1. Open Admin -> Data Download.
2. Select scope (teacher/class/owner as needed).
3. If using condition-root content, confirm target scope includes expected condition branches.
3. Download DataShop-format output.
4. Filter rows by lesson and unit.
5. Compute completion and accuracy summaries.

## Practical questions

### Who completed the lesson?

Use unit progression and final unit markers (`countcompletion` workflows) to identify completion rows per student.

### What is per-student accuracy?

Group by student, then compute:
- Correct count = rows with `Outcome = CORRECT`
- Attempt count = rows with scored outcomes
- Accuracy = correct / attempts

### Who is at risk?

Flag students with:
- Low last-attempt accuracy
- High timeout frequency
- Long inactivity since last trial

## Quality checks before sharing results

1. Confirm expected condition labels are present in exported rows.
2. Confirm at least one known student in each intended class/condition branch appears.
3. Confirm timestamp range matches the intended study window.

## See Also

- [Data Output](Data-Output)
- [Researcher Guide](Researcher-Guide)
- [Admin Reference](Admin-Reference)
- [Class Setup and Assignment Workflow](Class-Setup-and-Assignment-Workflow)
- [Troubleshooting](Troubleshooting)

