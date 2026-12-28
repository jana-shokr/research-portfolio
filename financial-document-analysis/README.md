# Large Language Models for Financial Document Analysis

**Research Assistant | McGill University — Desautels Faculty of Management**

Summer 2026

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

- Compared open-weight language models for French
  legal and financial document understanding.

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
