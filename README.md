# Query-by-Humming (Hum-to-Search)

Undergraduate Final Bachelor's Project: designing and implementing a **Query-by-Humming (QbH)** music retrieval system (similar to Google Hum to Search) using **Deep Metric Learning** and **FAISS** vector search, benchmarked against a classical **F0 + DTW** baseline.

---

## Overview & Motivation

In an earlier project (`DemoShazam`, built in C# / .NET 8), exact spectral-peak audio fingerprinting (`STFT` + 32-bit anchor/target hashes + inverted index) was implemented for matching recorded clips of original tracks. While effective for exact audio matching, deterministic fingerprinting fails on human humming due to:

1. **Modality / Timbre Gap:** Monophonic human humming or whistling vs. polyphonic studio recordings.
2. **Pitch Shift (Key Variance):** Humans rarely hum in the exact original musical key.
3. **Tempo Variations:** Natural speed fluctuations break fixed time-delta hashing.

This project addresses that gap with a **two-stage scientific approach** in **Python 3.10+**:

1. **Classical Baseline (`pYIN / CREPE + DTW`):** Extract fundamental frequency ($F_0$) pitch contours and match sequences using Dynamic Time Warping (`DTW`) as an interpretable benchmark.
2. **Modern Neural Pipeline (`CQT + Deep Metric Learning + FAISS`):** Map humming queries and reference songs into a shared latent embedding space (inspired by the ISMIR 2023 `CHAD` architecture using `CQT` / `CREPE` features, ResNet encoders, and Triplet/Contrastive Loss), then perform fast nearest-neighbor retrieval with **FAISS**.

---

## Repository Structure

```text
query-by-humming/
├── 01-Research-and-Papers/
│   ├── 2312.01092v1.pdf                  # Core paper: Amatov et al. (ISMIR 2023, CHAD)
│   ├── papers-summary.md                 # Summary of core & supporting papers + Shazam comparison
│   └── Literature-Review-Papers.md       # 5 peer-reviewed papers (SIGMOD/ICASSP/ISMIR) + BibTeX
├── 02-Learning-Guides/
│   └── 01-from-shazam-to-hum-to-search.md # Step-by-step conceptual guide from DemoShazam to QbH
├── 03-Professor-Proposal/
│   ├── Project-Proposal-QbH-v4.docx      # Final formatted university proposal (Persian)
│   └── proposal-pitch.md                 # Architecture diagram, scope, metrics & 5-min pitch
├── 04-Code-and-Cloud/
│   ├── gcp-300-credit-plan.md            # GCP budget & architecture plan (Compute Engine, GCS, Cloud Run)
│   └── required-gcp-access.md            # GCP setup, quotas, APIs & security checklist
├── 05-Final-Report/
│   └── .gitkeep                          # Placeholder for the final Bachelor's thesis report
├── .gitignore
└── README.md
```

---

## Planned Technical Stack

- **Language:** Python 3.10+
- **Audio & Pitch Extraction:** `librosa`, `torchaudio`, `pYIN`, `CREPE`
- **Deep Learning & Vector Search:** `PyTorch`, `FAISS`
- **Cloud Infrastructure (GCP):** Compute Engine (`NVIDIA T4` in `us-central1`), Cloud Storage, Cloud Run
- **Demo / API:** `FastAPI` + web microphone interface

### Evaluation Metrics (MIREX QbH Standard)

- **Top-K Hit Rate / Recall@K** (`Top-1`, `Top-5`, `Top-10`)
- **Mean Reciprocal Rank (`MRR`)**
- **Query Latency** (classical `DTW` vs. `FAISS` vector search)

---

## Core Literature References

- **Amatov et al. (ISMIR 2023):** *A Semi-Supervised Deep Learning Approach to Dataset Collection for Query-by-Humming Task* — [arXiv:2312.01092](https://arxiv.org/abs/2312.01092) | [CHAD Repo](https://github.com/amanteur/CHAD)
- **Zhu & Shasha (ACM SIGMOD 2003):** *Warping Indexes with Envelope Transforms for Query by Humming*
- **Mauch & Dixon (IEEE ICASSP 2014):** *pYIN: A Fundamental Frequency Estimator Using Probabilistic Threshold Distributions*
- **Kim et al. (IEEE ICASSP 2018):** *CREPE: A Convolutional Representation for Pitch Estimation*
- **Du et al. (IEEE ICASSP 2021):** *ByteCover: Cover Song Identification via Multi-Loss Training*
- **Du et al. (IEEE ICASSP 2024):** *ByteHum: Fast and Accurate Query-by-Humming in the Wild*

---

## Project Roadmap

- [x] Topic selection & primary paper approval (`ISMIR 2023 / CHAD`)
- [x] Literature review & BibTeX bibliography compiled
- [x] University proposal document finalized (`Project-Proposal-QbH-v4.docx`)
- [x] GCP project setup & `NVIDIA T4` quota verified (`us-central1`)
- [ ] Classical baseline implementation (`pYIN + DTW`) & evaluation harness
- [ ] Neural metric learning pipeline (`CQT / CREPE + ResNet + FAISS`) on GCP
- [ ] Live demo (`FastAPI`) & final Bachelor's thesis report (`05-Final-Report/`)
