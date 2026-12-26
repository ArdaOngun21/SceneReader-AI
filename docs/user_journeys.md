# User journeys

## 9. User Journeys

Each scenario specifies an input, a sequence of actions and an observable outcome. The evaluators will define the expected outcome before testing. The external usability study will use the same tasks as the functional evaluation.

|Journey|Steps and expected behaviour|Pass condition|
| --- | --- | --- |
|J1 · Image validation|Open a rotated schedule, then try a damaged file and a file over the size limit.|The schedule appears upright. Both invalid inputs produce a clear message and zero hosted calls.|
|J2 · Evidence verification|Ask for the 08:15 platform, select the evidence and zoom into the cited line.|On 5 of 5 single-region fixtures the crop contains the answer and overlap with the reference box is at least 0.50.|
|J3 · Context retention|Ask “Where is it going?” after selecting a train. Then open a second timetable.|All five scripted dialogues use the intended row. The second image inherits no turns from the first.|
|J4 · Transcript correction|Change a misread digit, rerun and compare the two evidence views.|All five seeded edits reach the new request. Both versions remain visible and the original checksum is unchanged.|
|J5 · Abstention and deletion|Try two matching rows, then unreadable text. Save, reopen, export and delete.|The first case prompts clarification. The second gives no invented value. Export preserves status and deletion leaves zero related local files or rows.|

## 10. Success Criteria

Release requires successful completion of all five scenarios, isolation of session data, preservation of the original images and explicit consent for hosted requests.

Selective visual question answering involves a trade-off between error rates and the proportion of questions answered [7](proposal.md#26-references). The thresholds below are prospective project criteria. The held-out sample will remain fixed regardless of performance.

|Measure|Target and decision rule|
| --- | --- |
|Automatic accuracy|Prefer B over A if its mean VQA score improves by at least 3 percentage points, grounding does not fall and answer coverage drops by at most 5 points.|
|Evidence and refusal|Target at least 90% supported answers among answers given and 80% correct abstention on unreadable challenge cases. Report counts alongside percentages.|
|Human correction|Measure fixes and regressions on edited cases. Offer correction as an optional step if fixes exceed regressions and median edit time is at most 30 seconds.|
|Usability|Aim for at least 12 of 15 unaided task completions by the first three external reviewers. Report all further sessions separately.|
