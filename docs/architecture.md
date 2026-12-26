# Architecture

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

BLIP-2 illustrates how a vision encoder can supply visual information to a language model [8](proposal.md#26-references). The present study will vary the information supplied at inference time. The model version, image, question and decoding parameters will remain fixed across conditions. Each trial will begin in a fresh session.

TextOCR documents the diversity of text shapes in natural images [9](proposal.md#26-references). The application will preserve the source bytes and create a consistently oriented copy. It will record rotation, resizing and crop offsets. When a detection comes from a processed view, the inverse transformation maps its corners back to the original. Low contrast may trigger enhancement. Unreadable detail will prompt a new photo.

## 13. Technologies

|Component|Selection and rationale|
| --- | --- |
|Interface and data|Python and Streamlit support an interactive prototype. SQLite stores versioned local records without a separate database server.|
|Image processing|Pillow handles decoding and orientation. OpenCV prepares derived views. EasyOCR provides CPU-based text detection, regions and confidence.|
|Inference and checks|A provider adapter isolates the hosted VLM. Pydantic checks the output schema. Pytest and a mock adapter support repeatable offline checks.|
