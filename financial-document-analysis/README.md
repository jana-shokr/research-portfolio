<div align="center">

<img src="../assets/financial-banner.svg"
     width="100%"
     alt="Financial Document Analysis — Jana Shokr" />

**Research Assistant — McGill University**

Desautels Faculty of Management · Summer 2026

</div>

---

## Research Overview

This research explored the application of locally deployed
large language models to information extraction from French
corporate documents.

The objective was to identify executives and shareholders
from unstructured OCR documents while improving extraction
reliability, computational efficiency, and reproducibility.

## Technical Contributions

- Developed a local LLM inference pipeline using
  Qwen2.5-32B-Instruct.

- Compared open-weight language models for French legal
  and financial document understanding.

- Implemented structured candidate extraction and
  deterministic Python-based validation.

- Investigated dynamic token allocation and document
  chunking strategies for long-document processing.

- Parallelized inference workloads across high-performance
  computing resources.

- Evaluated extraction quality, computational performance,
  and alternative prompting strategies.

## System Architecture

The pipeline combined generative AI with deterministic
software engineering techniques.

```mermaid
flowchart TD
    A[OCR Documents] --> B[Document Preprocessing]
    B --> C[Token Management]
    C --> D[Local LLM Inference]
    D --> E[Candidate Extraction]
    E --> F[Python Validation]
    F --> G[Structured Output]
    E --> H[Intermediate Audit Records]

    classDef navy fill:#121D38,stroke:#D4B678,color:#EEE3CE;
    class A,B,C,D,E,F,G,H navy;
```

## Engineering Challenges

| Challenge | Approach |
|---|---|
| Model hallucinations | Evidence-based candidate validation |
| Long input documents | Dynamic token budgeting and chunking experiments |
| Inconsistent outputs | Structured JSON extraction and normalization |
| Computational cost | GPU inference benchmarking and parallel processing |
| Extraction reliability | Manual evaluation and precision-recall analysis |

## Evaluation

The pipeline was evaluated using entity-level precision
and recall, inference runtime, token usage, and regression
analyses examining computational performance.

Particular attention was given to the trade-offs between
extraction completeness, accuracy, and resource constraints.

## Technologies

![Python](https://img.shields.io/badge/Python-121D38?style=flat-square&logo=python&logoColor=EEE3CE)
![PyTorch](https://img.shields.io/badge/PyTorch-121D38?style=flat-square&logo=pytorch&logoColor=EEE3CE)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-121D38?style=flat-square&logo=huggingface&logoColor=EEE3CE)
![Linux](https://img.shields.io/badge/Linux-121D38?style=flat-square&logo=linux&logoColor=EEE3CE)
![NVIDIA](https://img.shields.io/badge/NVIDIA_GPU-121D38?style=flat-square&logo=nvidia&logoColor=EEE3CE)
![Jupyter](https://img.shields.io/badge/Jupyter-121D38?style=flat-square&logo=jupyter&logoColor=EEE3CE)

**Additional tools:** Qwen2.5-32B-Instruct, SLURM,
pandas, NumPy, scikit-learn.

## Research Availability

This page summarizes my individual research contributions.
The original source code, datasets, internal prompts,
and unpublished findings are not publicly distributed.

---

<div align="center">

[Return to Research Portfolio](../README.md)

</div>
