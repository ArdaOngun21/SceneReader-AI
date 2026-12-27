# Project progress

## 27 December 2026 · Local prototype

The Streamlit prototype now validates JPEG and PNG uploads, corrects image orientation and highlights the words supporting each answer. Users can edit OCR readings, compare versions and save, reopen, export or delete local sessions. This update documents work completed locally.

### Offline verification

All 54 automated tests passed in the working directory and in a clean Git archive using the same installed dependencies. Windows OCR identified 18 words in a generated timetable. The median time to decode the image and run OCR was 0.166 seconds across five warm runs.

| Timetable condition | Correct platforms | Correct destination follow-ups |
| --- | ---: | ---: |
| Original | 5/5 | 5/5 |
| Four-degree skew | 5/5 | 5/5 |
| Blur | 4/5 | 4/5 |
| Blur with sharpening | 5/5 | 5/5 |
| Low contrast | 0/5 | 0/5 |
| Low contrast with enhancement | 5/5 | 5/5 |

These results describe one synthetic timetable. A separate dry run used scripted responses for 30 pilot trials and 390 evaluation trials across the image-only, OCR-assisted and corrected-OCR paths. It exercised consent checks, spending limits, evidence review and paired scoring. No hosted model requests were made and no API charges were incurred. TextVQA accuracy remains unmeasured.

### Next steps

Verify image permissions for ten TextVQA training examples, reproduce the setup in a fresh environment and validate EasyOCR. Confirm model compatibility, retention terms and pricing before the live pilot scheduled for 30 December.

## 26 December 2026

The proposal defines three experimental conditions, five user journeys, a sampling protocol and a cost ceiling. The repository separates application development, experimental runs, evaluation and documentation.

## Planned milestones

| Target | Scope |
| --- | --- |
| 30 December 2026 | Direct baseline, dataset access and cost pilot |
| 6 January 2027 | OCR, evidence, corrections, sessions and frozen evaluation sample |
| 13 January 2027 | Evaluation, usability review, reporting and demonstration |
| 14 January 2027 | Final submission |
