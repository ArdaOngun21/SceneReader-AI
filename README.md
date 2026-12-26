# SceneReader AI

Visual text and question answering for photographs of signs, schedules and labels.

**University of Europe for Applied Sciences · Deep Learning & Generative AI**
Final submission date: 14 January 2027

[Project proposal](docs/proposal.md) · [PDF](docs/SceneReader_AI_Final_Proposal.pdf) · [Progress](PROGRESS.md) · [Changelog](CHANGELOG.md)

## Research question

Does explicit optical character recognition improve answer accuracy without reducing the proportion of answers supported by visible evidence?

The study will compare the same vision-language model under three conditions. The direct baseline uses the image and question. The assisted condition adds detected text and coordinates. The third condition lets a reviewer correct the transcript before inference.

The evaluation will use 100 held-out TextVQA questions and 30 additional photographs. It will assess answer accuracy, supporting evidence, abstention, review time, latency and cost.

## Study design

- [Architecture and methods](docs/architecture.md)
- [User journeys and success criteria](docs/user_journeys.md)
- [Dataset and licence review](docs/dataset_review.md)
- [Evaluation plan](docs/evaluation_plan.md)
- [API and compute budget](docs/api_budget.md)
- [Data handling](data/README.md)

## Team

| Contributor | Responsibility |
| --- | --- |
| Arda Ongun | Image preprocessing, OCR and coordinate mapping |
| Navaneeth Narayanan Potty | VLM inference, evidence validation and scoring |
| Manikanteswara Reddy Mukkamalla | User interface, session management and usability evaluation |

## Development status

The project is in the design phase. No application release or experimental results are available.
