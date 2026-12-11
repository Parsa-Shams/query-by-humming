# Query-by-Humming (Hum-to-Search)

A **Query-by-Humming (QbH)** music retrieval system (similar to Google Hum to Search) using **Deep Metric Learning** and **FAISS** vector search, benchmarked against a classical **$F_0$ + DTW** baseline.

> Developed as an undergraduate Bachelor's final project, building on lessons from an earlier exact audio-fingerprinting project (`DemoShazam`).

---

## Problem & Motivation

Traditional audio-fingerprinting systems (such as Shazam-style `STFT` spectral-peak hashing) rely on exact time-frequency matches from the same studio recording. They fail when a user hums or whistles a melody due to three simultaneous domain shifts:

1. **Modality & Timbre Gap:** Monophonic human humming vs. polyphonic studio tracks with accompaniment.
2. **Pitch Shift (Key Variance):** Humans rarely hum in the exact original musical key.
3. **Tempo Variations:** Natural timing fluctuations break fixed time-delta hashing.

---

## Technical Approach

The system follows a two-stage pipeline in **Python 3.10+**:

1. **Classical Baseline (`pYIN / CREPE + DTW`):**
   - Extract fundamental frequency ($F_0$) pitch contours from humming queries and reference melodies.
   - Match key-normalized contours using subsequence **Dynamic Time Warping (`DTW`)** as an interpretable benchmark.
2. **Neural Metric Learning + Vector Search (`CQT / CREPE + ResNet + FAISS`):**
   - Map humming queries and polyphonic reference tracks into a shared embedding space using `CQT` / `CREPE` representations and a ResNet-based encoder trained with **Triplet / Contrastive Loss** (building on the ISMIR 2023 `CHAD` approach).
   - Index track segment embeddings in **FAISS** for fast approximate nearest-neighbor retrieval.

### Evaluation Metrics (MIREX QbH Standard)

- **Top-K Hit Rate / Recall@K** (`Top-1`, `Top-5`, `Top-10`)
- **Mean Reciprocal Rank (`MRR`)**
- **Query Latency** (`DTW` vs. `FAISS`)

---

## Repository Structure

```text
query-by-humming/
├── research/
│   ├── 2312.01092v1.pdf      # Core reference paper: Amatov et al. (ISMIR 2023, CHAD)
│   └── literature-review.md  # Curated MIR/QbH literature survey & BibTeX references
├── .gitignore
└── README.md
```

---

## Planned Tech Stack

- **Language:** Python 3.10+
- **Audio & Pitch Extraction:** `librosa`, `torchaudio`, `pYIN`, `CREPE`
- **Deep Learning & Vector Search:** `PyTorch`, `FAISS`
- **Training & Serving:** Google Cloud Platform (`Compute Engine` with `NVIDIA T4`, `Cloud Storage`, `Cloud Run`), `FastAPI`

---

## Key References

- **Amatov et al. (ISMIR 2023):** *A Semi-Supervised Deep Learning Approach to Dataset Collection for Query-by-Humming Task* — [arXiv:2312.01092](https://arxiv.org/abs/2312.01092) | [CHAD Repo](https://github.com/amanteur/CHAD)
- **Zhu & Shasha (ACM SIGMOD 2003):** *Warping Indexes with Envelope Transforms for Query by Humming*
- **Mauch & Dixon (IEEE ICASSP 2014):** *pYIN: A Fundamental Frequency Estimator Using Probabilistic Threshold Distributions*
- **Kim et al. (IEEE ICASSP 2018):** *CREPE: A Convolutional Representation for Pitch Estimation*
- **Du et al. (IEEE ICASSP 2021):** *ByteCover: Cover Song Identification via Multi-Loss Training*
- **Du et al. (IEEE ICASSP 2024):** *ByteHum: Fast and Accurate Query-by-Humming in the Wild*

---

## Roadmap

- [x] Research foundation & literature survey (`research/`)
- [ ] Classical baseline (`pYIN + DTW`) and MIREX evaluation harness
- [ ] Neural metric learning pipeline (`CQT / CREPE + ResNet + FAISS`)
- [ ] Microphone query API & demo (`FastAPI`)
