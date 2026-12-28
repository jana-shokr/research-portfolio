<div align="center">

<img src="../assets/voice-clone-banner.svg"
     width="100%"
     alt="Acoustic Voice Clone Detection — Jana Shokr" />

**Undergraduate Researcher — McGill University**

Shared Reality Lab · January – May 2026

[Read the Paper](https://arxiv.org/abs/2605.08165)

</div>

---

## Research Overview

This research investigated lightweight and interpretable
methods for identifying degraded voice-cloning outputs
through source-output acoustic consistency.

The objective was to develop a computationally efficient
first-pass screening method capable of identifying severe
speech synthesis failures without relying on complex
learned speech-quality models.

The work was motivated by applications requiring reliable
synthetic speech, including voice-based therapeutic systems.

## Publication

**Low-Cost Detection of Degraded Voice Clones via
Source-Output Acoustic Consistency**

Jana Shokr, Minos Papadopoulos, Jeremy Cooperstock,
and Pavo Orepić.

arXiv preprint — May 2026.

[Read the full paper](https://arxiv.org/abs/2605.08165)

## Technical Contributions

- Developed a Python-based acoustic feature extraction
  pipeline using Parselmouth and Praat.

- Investigated fundamental frequency as an indicator of
  source-output acoustic consistency.

- Developed and evaluated an asymmetric threshold-based
  classification approach for degraded synthesis detection.

- Investigated complementary acoustic descriptors,
  including harmonicity and vocal tract length.

- Contributed to quantitative evaluation, spectrographic
  analysis, and interpretation of vocoder failure patterns.

- First-authored the resulting research preprint.

## Acoustic Features

| Feature | Description |
|---|---|
| Fundamental frequency (F0) | Measures source-related pitch consistency |
| Harmonics-to-Noise Ratio (HNR) | Measures harmonic clarity and periodicity |
| Vocal tract length (VTL) | Represents filter-related vocal characteristics |

## Methodology

The research evaluated paired source and synthesized speech
samples across two vocoder architectures: WaveRNN and HiFi-GAN.

Acoustic features were extracted from each signal and their
source-output deviations were analyzed using independently
optimized asymmetric classification thresholds.

```mermaid
flowchart TD
    A[Source Audio] --> C[Acoustic Feature Extraction]
    B[Synthesized Audio] --> C
    C --> D[Source-Output Comparison]
    D --> E[Asymmetric Threshold Classification]
    E --> F[Acceptable Output]
    E --> G[Degraded Output]
    F --> H[Evaluation Against Human Labels]
    G --> H

    classDef navy fill:#121D38,stroke:#D4B678,color:#EEE3CE;
    class A,B,C,D,E,F,G,H navy;
```

## Classification Approach

For a given acoustic feature, let X represent the source
value and Y represent the synthesized output value.

The source-output deviation is defined as:

$$d = Y - X$$

An output is classified as acceptable when its deviation
falls within an asymmetric acceptance interval:

$$T_{neg} \leq d \leq T_{pos}$$

The positive and negative thresholds are optimized independently.

## Experimental Results

The study evaluated 94 human-labeled voice-cloning samples
across two vocoder architectures.

| Acoustic Feature | WaveRNN (n=54) | HiFi-GAN (n=40) |
|---|---:|---:|
| Fundamental Frequency | 85.19% | 77.50% |
| Harmonics-to-Noise Ratio | 85.19% | 80.00% |
| Vocal Tract Length | 64.81% | 67.50% |

These accuracy values are reported in the research preprint.

## Key Findings

- Fundamental frequency and HNR were the most informative
  features across the evaluated vocoders.

- Pitch consistency and harmonic integrity captured
  partially distinct synthesis failure patterns.

- Simple threshold-based acoustic methods showed potential
  as computationally lightweight screening mechanisms.

- Threshold calibration may need to be adapted to
  individual vocoder architectures.

## Limitations and Future Directions

The evaluated datasets were relatively small, and thresholds
were optimized on the evaluated samples. Further validation
on larger, independent datasets is necessary.

Future directions include combining complementary acoustic
features, evaluating additional vocoder architectures,
and comparing against learned speech-quality predictors.

## Technologies

![Python](https://img.shields.io/badge/Python-121D38?style=flat-square&logo=python&logoColor=EEE3CE)
![Parselmouth](https://img.shields.io/badge/Parselmouth-121D38?style=flat-square)
![Praat](https://img.shields.io/badge/Praat-121D38?style=flat-square)
![Signal Processing](https://img.shields.io/badge/Signal_Processing-121D38?style=flat-square)
![Acoustic Analysis](https://img.shields.io/badge/Acoustic_Analysis-121D38?style=flat-square)

## Research Availability

The original implementation is not currently included
in this repository.

The research methodology, experimental results, and
discussion are available in the publicly accessible preprint,
which has not been peer reviewed.

---

<div align="center">

[Return to Research Portfolio](../README.md)

</div>
