# Evaluation plan

## 16. Baseline Model

### Path A · Direct VLM

The baseline receives only the image, question and a fixed instruction requesting a short answer, status and supporting region. A simulated service will verify that the request excludes OCR, previous turns and annotations. Li et al. [14](proposal.md#26-references) studied object hallucination in VLMs. Here, reviewers will assess a distinct failure mode, namely text claims unsupported by the image. Invalid or absent boxes will trigger abstention.

## 17. Proposed Approaches

### Path B · OCR-assisted

Local OCR adds numbered text regions, original-image coordinates and detector confidence to the same image and question. The VLM must cite region IDs. The validator rejects unknown IDs and displays the cited crop for human inspection. Confidence describes the reading of a region and does not establish that the answer is correct.

### Path C · User-corrected OCR

A reviewer sees the image and transcript before seeing any predictions or reference answers. They may repair visible transcription mistakes or leave the reading unchanged. The system records the original value, revision and time spent. It reruns B with the reviewed transcript for every question, including unchanged cases. This path measures assisted performance with human labour.

## 18. Evaluation Plan

The 130 questions will yield 390 evaluations. After transcript review, the team will randomise trial order, retain failed trials in the denominator and record retries. Only transport failures will be retried. Invalid model outputs will count as failures. Benchmark and challenge results will be reported separately.

|Measure|Calculation and interpretation|
| --- | --- |
|VQA accuracy|Apply official answer normalisation [15](proposal.md#26-references). For each of the ten groups of nine human answers, score the smaller of 1 and the match count divided by 3. Average the ten scores, then average across all 100 questions. Score non-answers as zero.|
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
