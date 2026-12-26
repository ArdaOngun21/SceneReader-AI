# API budget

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
