## 1. Project Title

**SceneReader AI — Visual Text and Question Answering**

University of Europe for Applied Sciences · Deep Learning & Generative AI

Arda Ongun, Navaneeth Narayanan Potty and Manikanteswara Reddy Mukkamalla

Final submission date: 14 January 2027

## 2. Executive Summary

This study will examine whether explicit optical character recognition (OCR) improves the accuracy and visual grounding of answers to questions about text in photographs. SceneReader AI will display each answer alongside the image region that supports it. When the evidence is ambiguous or illegible, the application will request clarification or a clearer image.

The experiment will compare three conditions using the same vision-language model (VLM). The first uses the image and question alone, the second adds OCR output, and the third permits human correction of that output. Paired comparisons on 100 held-out TextVQA questions [1] and 30 additional photographs will quantify changes in accuracy, evidence quality, latency and cost.

## 3. Problem Statement

A passenger may ask which platform serves the 08:15 train. A system can recognise all digits correctly yet select the platform from an adjacent row. The problem therefore involves both transcription and the association of a question with the correct visual evidence. A follow-up about the destination must preserve the identity of the selected train.

## 4. Motivation

TextVQA [1] and ST-VQA [2] require systems to interpret scene text in its visual context. Hu et al. [3] modelled interactions between question words, visual objects and recognised text. Their work motivates a controlled comparison of the same model with and without an explicit transcript.

Chen et al. [4] found that localisation can be difficult when evidence occupies a small region or requires text recognition. SceneReader AI will therefore evaluate the accuracy of the answer and the adequacy of the highlighted evidence separately.

## 5. Intended Users

The intended users include travellers reading schedules, shoppers comparing labels and readers who need enlarged text. VizWiz documented questions posed by blind photographers, including cases where the image did not support an answer [5]. The prototype will support English questions about still images. Its small usability study will not establish accessibility across user populations.

## 6. Project Objectives

The primary research question is whether adding OCR improves accuracy without reducing the proportion of answers supported by visual evidence. The secondary question is whether human correction improves accuracy enough to justify the additional review time.

The study will compare these conditions without fine-tuning the model. Following the human–AI interaction guidelines of Amershi et al. [6], users will be able to inspect and correct individual readings without repeating the full task. The study excludes live video, navigation and automatic translation.

## 7. Functional Requirements

|ID|User action|Required system response|
| --- | --- | --- |
|F1|Open a photo|Validate a JPEG or PNG, display it upright and offer zoom. Explain any rejection before calling a model.|
|F2|Ask a question|Allow selection of direct, OCR-assisted or corrected OCR mode. Show the answer, status and source crop together.|
|F3|Inspect evidence|Highlight cited regions on the original view. Show detected text and confidence for OCR regions. Distinguish model boxes from OCR boxes.|
|F4|Repair a reading|Allow edits to a detected word. Preserve the source and raw transcript, version the edit and compare the old and new answers.|
|F5|Continue a dialogue|Resolve follow-ups against the active image. Ask which item is meant when more than one matches. Request a clearer view when needed.|
|F6|Manage a session|Offer opt-in saving, reopening, JSON export and local deletion. Keep each answer linked to the image and transcript version used.|

## 8. Non-Functional Requirements

|Quality|Proposed acceptance condition|
| --- | --- |
|Responsiveness|On the recorded reference laptop, target a warm median of 10 seconds or less for automatic paths. Show progress and offer recovery after 30 seconds.|
|Integrity|Reject unknown region IDs and out-of-bounds boxes. Preserve original bytes through every edit and prevent history crossing between images.|
|Accessibility|Use labelled controls, keyboard navigation and a textual region description alongside each highlight. Verify the main flow at 200% zoom.|
|Reproducibility|Record package versions, prompts, model ID, seed and preprocessing settings. Run offline tests without paid API access.|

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

Selective visual question answering involves a trade-off between error rates and the proportion of questions answered [7]. The thresholds below are prospective project criteria. The held-out sample will remain fixed regardless of performance.

|Measure|Target and decision rule|
| --- | --- |
|Automatic accuracy|Prefer B over A if its mean VQA score improves by at least 3 percentage points, grounding does not fall and answer coverage drops by at most 5 points.|
|Evidence and refusal|Target at least 90% supported answers among answers given and 80% correct abstention on unreadable challenge cases. Report counts alongside percentages.|
|Human correction|Measure fixes and regressions on edited cases. Offer correction as an optional step if fixes exceed regressions and median edit time is at most 30 seconds.|
|Usability|Aim for at least 12 of 15 unaided task completions by the first three external reviewers. Report all further sessions separately.|

## 11. System Architecture

The interface, image processing and session storage run locally. Only the selected inference request crosses the device boundary. The direct path remains usable with OCR disabled. The two assisted paths share the same detector output until a user saves a correction.

```mermaid
flowchart TD
    U["Validate photo and question locally"] --> A["A · Image only"]
    U --> O["Local OCR and original coordinates"]
    O --> B["B · Detected regions"]
    O --> C["C · User-reviewed regions"]
    A --> G["Consent check"]
    B --> G
    C --> G
    G --> V["Hosted VLM"]
    V --> R["Validate response locally"]
    R --> E["Evidence or clarification"]
    R --> S["Optional local history, export and deletion"]
```

*Figure 1. Each path sends the image and question. B adds detected regions. C adds the reviewed version. Only validated results enter the evidence viewer and optional local history.*

## 12. Methodology

BLIP-2 illustrates how a vision encoder can supply visual information to a language model [8]. The present study will vary the information supplied at inference time. The model version, image, question and decoding parameters will remain fixed across conditions. Each trial will begin in a fresh session.

TextOCR documents the diversity of text shapes in natural images [9]. The application will preserve the source bytes and create a consistently oriented copy. It will record rotation, resizing and crop offsets. When a detection comes from a processed view, the inverse transformation maps its corners back to the original. Low contrast may trigger enhancement. Unreadable detail will prompt a new photo.

## 13. Technologies

|Component|Selection and rationale|
| --- | --- |
|Interface and data|Python and Streamlit support an interactive prototype. SQLite stores versioned local records without a separate database server.|
|Image processing|Pillow handles decoding and orientation. OpenCV prepares derived views. EasyOCR provides CPU-based text detection, regions and confidence.|
|Inference and checks|A provider adapter isolates the hosted VLM. Pydantic checks the output schema. Pytest and a mock adapter support repeatable offline checks.|

## 14. Dataset

TextVQA contains 45,336 questions about 28,408 Open Images photographs [1]. Each labelled question has ten human answers. The public test split omits the answers, so the benchmark will use previously unseen questions from the validation split [10].

|Collection|Selection and preparation|Purpose|
| --- | --- | --- |
|Training pilot|Choose 10 training images with distinct IDs. Exclude these IDs from subsequent evaluation.|Check connectivity, prompt format, coordinate conversion and billed usage.|
|Held-out benchmark|Select 100 validation images, one question each. Select 25 images in each density and quality group.|Compare all three paths on the same questions and show which groups benefit.|
|Challenge uploads|Create 30 non-sensitive photos with six each for rotation, blur, clutter, low contrast and ambiguity.|Test robustness, clarification and refusal on cases that users can reproduce.|

### Sampling protocol

Two reviewers will label visible text density and image quality before seeing predictions. Six or more visible words count as dense. Degraded images have noticeable blur, occlusion, skew or poor contrast affecting the requested text. Disagreements will be resolved together. We will sample eligible IDs with seed 42, remove duplicates and freeze a manifest.

For the challenge set, we will label each question as answerable, ambiguous or unreadable and mark the supporting region where available. We will include at least ten unreadable cases and five ambiguous cases. We will keep reference answers separate from model inputs and from the person correcting OCR.

## 15. Dataset License Review

The TextVQA dataset card [10] identifies the dataset licence as Creative Commons Attribution 4.0 [11]. Open Images [12] lists photographs under Attribution 2.0 [13] and advises users to verify individual licences. The attribution register will distinguish the question source from the underlying photograph.

|Before use|Team procedure|
| --- | --- |
|Select an image|Record its ID, creator, source URL, licence link and changes in an attribution register. Replace uncertain items from the same group before freezing the sample.|
|Send or publish|Check rights, privacy and provider terms before transmission. Exclude sensitive material. Use team-owned examples for the public demo.|
|Share the work|Publish code, permitted IDs, sampling instructions and aggregate scores. Keep restricted copies and identifiable uploads out of Git and provide attribution for reused material.|

## 16. Baseline Model

### Path A · Direct VLM

The baseline receives only the image, question and a fixed instruction requesting a short answer, status and supporting region. A simulated service will verify that the request excludes OCR, previous turns and annotations. Li et al. [14] studied object hallucination in VLMs. Here, reviewers will assess a distinct failure mode, namely text claims unsupported by the image. Invalid or absent boxes will trigger abstention.

## 17. Proposed Approaches

### Path B · OCR-assisted

Local OCR adds numbered text regions, original-image coordinates and detector confidence to the same image and question. The VLM must cite region IDs. The validator rejects unknown IDs and displays the cited crop for human inspection. Confidence describes the reading of a region and does not establish that the answer is correct.

### Path C · User-corrected OCR

A reviewer sees the image and transcript before seeing any predictions or reference answers. They may repair visible transcription mistakes or leave the reading unchanged. The system records the original value, revision and time spent. It reruns B with the reviewed transcript for every question, including unchanged cases. This path measures assisted performance with human labour.

## 18. Evaluation Plan

The 130 questions will yield 390 evaluations. After transcript review, the team will randomise trial order, retain failed trials in the denominator and record retries. Only transport failures will be retried. Invalid model outputs will count as failures. Benchmark and challenge results will be reported separately.

|Measure|Calculation and interpretation|
| --- | --- |
|VQA accuracy|Apply official answer normalisation [15]. For each of the ten groups of nine human answers, score the smaller of 1 and the match count divided by 3. Average the ten scores, then average across all 100 questions. Score non-answers as zero.|
|Grounding|Two reviewers check whether the highlighted crop supports each displayed answer. Divide supported answers by all displayed answers. For single boxes, compute intersection area divided by union area.|
|Coverage and safety|Report answered questions over all attempts, correct refusals over unreadable cases and clarification requests over ambiguous cases. Report a zero denominator as unavailable.|
|Time and cost|Compare median and 95th-percentile latency, API spend per attempted question and review time. List paired wins, losses and ties for B versus A and C versus B.|

We will report paired 95% bootstrap intervals over benchmark image IDs using 2,000 resamples. Small subgroups are exploratory. Each failure will be classified as an OCR, evidence selection, reasoning or system error, with a second cause recorded when needed.

## 19. Testing Strategy

Testing will start with deterministic fixtures. Live model checks will use approved examples and a capped budget. This separates software defects from variation in model responses.

|Level|Checks|Evidence and timing|
| --- | --- | --- |
|Unit · automated|Validate MIME type, decoded size, answer normalisation, inverse box transforms, OCR versions and spend limits.|Run Pytest on every change. Store the pass count and failing fixture IDs.|
|Integration · automated|Use a fake VLM to return malformed data, unknown regions, refusals and timeouts. Inspect A for OCR leakage. Exercise save, reopen, export and deletion.|Run before each release. Confirm that failed requests create no duplicate turns and that fresh sessions are isolated.|
|End to end · mixed|Run J1–J5 with fixed images, scripted inputs and a human check of the actual highlight. Compare original and edited evidence.|Record a pass or failure per journey, attach redacted evidence and repeat any failed case after repair.|
|Usability · manual|Ask at least three people outside the team to complete all five journeys without coaching. Record time, success and points of confusion.|Capture 15 or more task outcomes. Reassess the most common difficulty after revision or justify retaining the design.|

### Reproduction and release checks

A second team member will install from a clean environment using the pinned dependency file, run the offline suite and launch the example session. The README will document the tested operating system, CPU, memory, model version, configuration and exact commands. A failed clean installation blocks the release.

## 20. Privacy and Security

The consent form will identify the inference provider, the fields transmitted and the applicable retention terms. If a participant declines transmission, only local OCR will be available.

We will restrict uploads to JPEG and PNG files up to 10 MB and 20 megapixels. We will verify decoded content, remove location metadata from transmitted copies and treat text in images as untrusted data. A sign containing instructions cannot authorise an action or change the system prompt.

Saving will be opt-in. A session will store its image ID, turns, OCR versions and evidence links. An export will omit credentials and raw image bytes. Local deletion will remove related files and database rows. It cannot remove a copy already exported or guarantee deletion by a provider. We will keep API keys in environment variables and exclude secrets, images and personal data from logs and Git.

## 21. API and Compute Budget

The study assumes a €15 ceiling for hosted inference. The unit cost is a planning assumption pending measurement. We will choose a model only after checking image input, evidence coordinates, data handling and actual billed usage in a pilot. No subscription or paid GPU is assumed.

|Activity|Calculation|Allowance|
| --- | --- | --- |
|Pilot|10 training questions × 3 paths × €0.025|€0.75|
|Benchmark|100 questions × 3 paths × €0.025|€7.50|
|Challenge uploads|30 questions × 3 paths × €0.025|€2.25|
|Live checks and demo|Up to 60 additional calls × €0.025|€1.50|
|Contingency|Rate variation, retries and billing overhead|€3.00|
|Total|480 planned calls before contingency|€15.00|

### Compute and spending controls

OCR, coordinate mapping, storage and scoring will run on an existing CPU laptop. We will log peak memory and runtime on the pilot. For each path, we will record image charges, input and output tokens, currency conversion and retries. The estimate assumes a blended €0.025 per call across paths. Human correction time is reported separately.

If the pilot exceeds the allowance, we will test a cheaper compatible endpoint or reduce the identical input resolution across all paths before freezing settings. We will forecast remaining spend before every batch and stop at the cap. Any shortfall and incomplete trials will be documented.

## 22. Risk Assessment

|Risk|Likelihood / impact|Trigger and response|Owner|
| --- | --- | --- | --- |
|OCR misreads|High / High|Low confidence or conflicting digits prompt a crop check, contrast adjustment or user correction.|Arda|
|Wrong evidence|Medium / High|Invalid boxes or unsupported claims trigger clarification or abstention. Inspect failures by path.|Navaneeth|
|Cost or outage|Medium / High|Reforecast after the pilot. Cap retries and use labelled replay fixtures for an offline demo.|Navaneeth|
|Privacy leak|Low / High|Block the request without consent. Isolate records, remove affected material and investigate.|Manikanteswara|
|Data access|Medium / High|Test image retrieval early. Replace unverifiable items before freezing and document exclusions.|Arda|
|Integration delay|Medium / Medium|If a journey fails at v0.2, prioritise essential fixes and defer nonessential interface revisions.|Manikanteswara|

## 23. Development Milestones

The work will proceed in three stages before submission on 14 January 2027. The initial commit will contain docs/proposal.md. Weekly progress records in PROGRESS.md and release histories will document implementation changes and experimental decisions.

```mermaid
gantt
    title Development schedule
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    Pilot and baseline :2026-12-27, 4d
    OCR and workspace :2026-12-27, 11d
    Integration and tests :2026-12-31, 11d
    Evaluation and review :2027-01-07, 7d
    Report and rehearsal :2027-01-07, 7d
    Submission :milestone, 2027-01-14, 0d
```

*Figure 2. Planned work from 27 December 2026 to 14 January 2027. Overlap allows early testing while individual components are still in development.*

|Target|Exit condition|
| --- | --- |
|30 Dec · v0.1|Agree on the request schema, verify dataset access and run the direct baseline. Complete the three-path cost pilot using a minimal OCR script and manual correction.|
|6 Jan · v0.2|Integrate evidence display, corrections, follow-ups, persistence and export. Freeze the sample and prompt versions. Run J1–J5 and log defects.|
|13 Jan · v1.0|Complete the comparison and usability review. Retest repairs, verify a clean installation and rehearse the ten-minute demonstration.|
|14 Jan · Final|Submit the tagged repository, instructions, evaluation evidence and report. Check that shared links work and that no restricted material is included.|

## 24. Team Responsibilities

Each member will allocate 10 hours to implementation, 6 hours to a complementary task and 4 hours to joint work. Weekly reviews of recorded hours will guide any redistribution of tasks.

|Team member|Implementation · 10 h|Second task · 6 h|Total|
| --- | --- | --- | --- |
|Arda Ongun|Prepare images, implement OCR and map boxes back to the source.|Curate challenge cases, verify image permissions and analyse OCR failures.|20 h|
|Navaneeth Narayanan Potty|Implement the three VLM paths, output checks and evidence selection.|Run paired scoring, evaluate latency and reconcile billed costs.|20 h|
|Manikanteswara Reddy Mukkamalla|Build the workspace, dialogue state and versioned session storage.|Implement export and deletion, then coordinate the usability review.|20 h|

Each 20-hour estimate includes two hours for independent checks, one for report preparation and one for the presentation. The total estimated effort is 60 person-hours.

## 25. Expected Outcomes

The primary hypothesis is that OCR will improve accuracy most on dense, legible images. A competing hypothesis is that erroneous transcripts may bias the model towards an incorrect reading. The paired design permits both improvements and regressions to be observed on the same questions.

### Interpretation of paired comparisons

The comparison of B with A estimates the effect of supplying detected text and coordinates. Comparing C with B estimates the effect of transcript review, including the time spent confirming unchanged readings. Edited cases will also be examined separately. Since difficult images may require more edits, this subgroup cannot represent the full sample.

For example, correcting a platform number may resolve a transcription error while leaving an incorrect row selection unchanged. Reviewers will inspect both the answer and the cited region before assigning a failure category. The choice of default condition will follow the criteria in Section 10.

|Deliverable|Evidence to include|
| --- | --- |
|Working prototype|A reproducible application and a ten-minute demonstration covering upload, evidence, follow-up, correction, an unsupported answer and deletion.|
|Evaluation report|A three-path comparison, subgroup results, correction times, cost ledger and error examples. Include missed targets and the usability change or rationale.|
|Repository and roadmap|Architecture, setup and test instructions, tagged releases, progress log and permitted fixtures. Prioritise future improvements according to observed failure rates.|

### Limits of interpretation

The benchmark intentionally balances four groups and cannot estimate the frequency of each condition in everyday use. Thirty difficult photos and three external reviewers can reveal specific problems but cannot establish population-wide reliability. Human-assisted performance must be interpreted alongside review time.

### Threats to validity

A single hosted model limits generalisation across providers. Prior exposure to public benchmark images during pre-training cannot be ruled out. Separate results for the additional photographs will help identify discrepancies between benchmark performance and performance on newly captured images. The final report will record the model identifier and evaluation date.

## AI Disclosure

The authors used OpenAI’s ChatGPT to help structure and draft this proposal, refine its academic language, identify relevant literature and format citations.

During the project, the authors will use generative AI as needed to explore technical approaches, assist with coding and debugging, develop tests and revise documentation. They will document substantive uses, verify references against the original sources and test AI-assisted code. The authors remain responsible for the methodology, analysis, interpretation and final submission.

## 26. References

[1] [A. Singh et al., “Towards VQA Models That Can Read,” in Proc. IEEE/CVF Conf. Computer Vision and Pattern Recognition (CVPR), 2019. arXiv:1904.08920.](https://arxiv.org/abs/1904.08920)

[2] [A. F. Biten et al., “Scene Text Visual Question Answering,” in Proc. IEEE/CVF Int. Conf. Computer Vision (ICCV), 2019. arXiv:1905.13648.](https://arxiv.org/abs/1905.13648)

[3] [R. Hu, A. Singh, T. Darrell, and M. Rohrbach, “Iterative Answer Prediction with Pointer-Augmented Multimodal Transformers for TextVQA,” in Proc. IEEE/CVF CVPR, 2020. arXiv:1911.06258.](https://arxiv.org/abs/1911.06258)

[4] [C. Chen, S. Anjum, and D. Gurari, “Grounding Answers for Visual Questions Asked by Visually Impaired People,” in Proc. IEEE/CVF CVPR, 2022. arXiv:2202.01993.](https://arxiv.org/abs/2202.01993)

[5] [D. Gurari et al., “VizWiz Grand Challenge: Answering Visual Questions from Blind People,” in Proc. IEEE/CVF CVPR, 2018. arXiv:1802.08218.](https://arxiv.org/abs/1802.08218)

[6] [S. Amershi et al., “Guidelines for Human-AI Interaction,” in Proc. CHI Conf. Human Factors in Computing Systems, 2019.](https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/)

[7] [S. Whitehead et al., “Reliable Visual Question Answering: Abstain Rather Than Answer Incorrectly,” in Proc. European Conf. Computer Vision (ECCV), 2022.](https://www.ecva.net/papers/eccv_2022/papers/136960146.pdf)

[8] [J. Li, D. Li, S. Savarese, and S. Hoi, “BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models,” in Proc. ICML, PMLR, vol. 202, pp. 19730–19742, 2023.](https://proceedings.mlr.press/v202/li23q)

[9] [A. Singh, G. Pang, M. Toh, J. Huang, W. Galuba, and T. Hassner, “TextOCR: Towards Large-Scale End-to-End Reasoning for Arbitrary-Shaped Scene Text,” in Proc. IEEE/CVF CVPR, 2021. arXiv:2105.05486.](https://arxiv.org/abs/2105.05486)

[10] [Facebook, “TextVQA,” Hugging Face dataset card. Accessed Dec. 26, 2026.](https://huggingface.co/datasets/facebook/textvqa)

[11] [Creative Commons, “Attribution 4.0 International,” CC BY 4.0. Accessed Dec. 26, 2026.](https://creativecommons.org/licenses/by/4.0/)

[12] [Google, “Open Images Dataset,” Facts and Figures, Licenses. Accessed Dec. 26, 2026.](https://storage.googleapis.com/openimages/web/factsfigures.html)

[13] [Creative Commons, “Attribution 2.0 Generic,” CC BY 2.0. Accessed Dec. 26, 2026.](https://creativecommons.org/licenses/by/2.0/)

[14] [Y. Li, Y. Du, K. Zhou, J. Wang, W. X. Zhao, and J.-R. Wen, “Evaluating Object Hallucination in Large Vision-Language Models,” in Proc. EMNLP, 2023, pp. 292–305. doi: 10.18653/v1/2023.emnlp-main.20.](https://aclanthology.org/2023.emnlp-main.20/)

[15] [VQA, “Evaluation Code,” Visual Question Answering. Accessed Dec. 26, 2026.](https://visualqa.org/evaluation.html)


