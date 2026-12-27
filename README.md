<p align="center"><img src="logo.svg" width="660" alt="BurnoutSignal — Bukhari Lab"></p>
<h2 align="center">From clinical narratives to computable burnout surveillance</h2>
<p align="center"><strong>A Bukhari Lab research project · St. John's University</strong></p>
<p align="center"><a href="https://arxiv.org/abs/2509.04497"><img src="https://img.shields.io/badge/arXiv-2509.04497-B31B1B?style=for-the-badge" alt="Preprint"></a> <a href="https://dblp.org/rec/conf/flairs/KeshtkarMHB26"><img src="https://img.shields.io/badge/FLAIRS-2026-417F89?style=for-the-badge" alt="Conference publication record"></a> <a href="https://www.youtube.com/watch?v=XBfgeUb-9q0"><img src="https://img.shields.io/badge/Watch-Project_Demo-D9534F?style=for-the-badge" alt="Demo"></a> <a href="https://bukharilab.org/"><img src="https://img.shields.io/badge/Bukhari_Lab-Website-9F192F?style=for-the-badge" alt="Bukhari Lab"></a></p>

[![Hugging Face research showcase](https://img.shields.io/badge/Hugging_Face-Research_Showcase-FFCC4D?style=for-the-badge)](https://huggingface.co/spaces/BukhariLab/BurnoutSignal)

## A new way to study clinician burnout

BurnoutSignal is a research framework for constructing a **computable, narrative-derived clinician burnout surveillance index** from medical notes and workload-related proxies. It investigates whether longitudinal patterns in ordinary clinical documentation can complement retrospective self-report instruments and metadata-only methods.

The central idea is to translate unstructured notes into measurable signals using domain-adapted NLP, lexical stress indicators, topics and workload features, then study how these signals change over time. The labels are weakly supervised proxies, not confirmed burnout diagnoses.

```mermaid
flowchart LR
 A[Clinical narratives] --> B[Clinical NLP]
 A --> C[Lexical stress cues]
 A --> D[Topic patterns]
 E[Workload proxies] --> F[Feature fusion]
 B --> F
 C --> F
 D --> F
 F --> G[Weakly supervised ordinal strata]
 G --> H[Longitudinal surveillance research]
```

## Research at a glance

| 10,000 | 0.84 | 0.89 |
|:---:|:---:|:---:|
| ICU discharge summaries analyzed | F1 on high-risk proxy labels | Recall on high-risk proxy labels |

The public preprint reports a provider-level logistic regression model with precision 0.80, recall 0.89 and F1 0.84 on its stratified hold-out set, compared with metadata-only baselines. These are study-specific results against proxy labels, not evidence of clinical diagnostic validity or generalization to a new hospital.

## Read the research

**A Narrative-Driven Computational Framework for Clinician Burnout Surveillance**

- [FLAIRS 2026 bibliographic record](https://dblp.org/rec/conf/flairs/KeshtkarMHB26): Fazel Keshtkar, Alyssa Meczkowska, Neeam Shahriar Hayder, Syed Ahmad Chan Bukhari (corresponding author).
- [arXiv preprint](https://arxiv.org/abs/2509.04497) · [PDF](https://arxiv.org/pdf/2509.04497): the 2025 preprint lists Syed Ahmad Chan Bukhari, Fazel Keshtkar and Alyssa Meczkowska. Cite the version you use.

## Watch the project demonstration

[![Watch the demo](https://img.youtube.com/vi/XBfgeUb-9q0/0.jpg)](https://www.youtube.com/watch?v=XBfgeUb-9q0)

## Explore the implementation

| Notebook | Purpose |
|---|---|
| [Final_Pipeline.ipynb](Final_Pipeline.ipynb) | Main feature extraction, weak supervision and classification pipeline |
| [temporal_dyn_pipeline.ipynb](temporal_dyn_pipeline.ipynb) | Temporal dynamics analysis |

## Data access and responsible use

The study uses credential-controlled [MIMIC-IV](https://physionet.org/content/mimiciv/) and [MIMIC-IV-Note](https://physionet.org/content/mimic-iv-note/2.2/) resources. Researchers must independently obtain the required credentials, training and data-access permissions through PhysioNet and comply with its applicable data-use terms. No raw clinical note data are released with this branding update.

BurnoutSignal is intended for methodological research and carefully governed workforce well-being studies. Clinical narratives and workload proxies can be affected by documentation style, role, specialty, institutional practice and confounding. It is not a clinical diagnostic tool and should not be used to evaluate individual employees or make employment, disciplinary or credentialing decisions. External validation and independent well-being measures are needed.

## Collaboration

Bukhari Lab · St. John's University · [Lab website](https://bukharilab.org)

Corresponding author: Syed Ahmad Chan Bukhari (bukharis@stjohns.edu).

> BurnoutSignal is the project-facing brand for the existing BurnoutSurveillanceAI research repository. The publication title, source notebooks and research record remain unchanged.
