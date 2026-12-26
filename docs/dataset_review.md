# Dataset review

## 14. Dataset

TextVQA contains 45,336 questions about 28,408 Open Images photographs [1](proposal.md#26-references). Each labelled question has ten human answers. The public test split omits the answers, so the benchmark will use previously unseen questions from the validation split [10](proposal.md#26-references).

|Collection|Selection and preparation|Purpose|
| --- | --- | --- |
|Training pilot|Choose 10 training images with distinct IDs. Exclude these IDs from subsequent evaluation.|Check connectivity, prompt format, coordinate conversion and billed usage.|
|Held-out benchmark|Select 100 validation images, one question each. Select 25 images in each density and quality group.|Compare all three paths on the same questions and show which groups benefit.|
|Challenge uploads|Create 30 non-sensitive photos with six each for rotation, blur, clutter, low contrast and ambiguity.|Test robustness, clarification and refusal on cases that users can reproduce.|

### Sampling protocol

Two reviewers will label visible text density and image quality before seeing predictions. Six or more visible words count as dense. Degraded images have noticeable blur, occlusion, skew or poor contrast affecting the requested text. Disagreements will be resolved together. We will sample eligible IDs with seed 42, remove duplicates and freeze a manifest.

For the challenge set, we will label each question as answerable, ambiguous or unreadable and mark the supporting region where available. We will include at least ten unreadable cases and five ambiguous cases. We will keep reference answers separate from model inputs and from the person correcting OCR.

## 15. Dataset License Review

The TextVQA dataset card [10](proposal.md#26-references) identifies the dataset licence as Creative Commons Attribution 4.0 [11](proposal.md#26-references). Open Images [12](proposal.md#26-references) lists photographs under Attribution 2.0 [13](proposal.md#26-references) and advises users to verify individual licences. The attribution register will distinguish the question source from the underlying photograph.

|Before use|Team procedure|
| --- | --- |
|Select an image|Record its ID, creator, source URL, licence link and changes in an attribution register. Replace uncertain items from the same group before freezing the sample.|
|Send or publish|Check rights, privacy and provider terms before transmission. Exclude sensitive material. Use team-owned examples for the public demo.|
|Share the work|Publish code, permitted IDs, sampling instructions and aggregate scores. Keep restricted copies and identifiable uploads out of Git and provide attribution for reused material.|
