<div align="center">

<img src="../assets/multimodal-banner.svg"
     width="100%"
     alt="Multimodal Model Interpretability — Jana Shokr" />

**Undergraduate Researcher — MAIS Kernel**

McGill Artificial Intelligence Society

October 2026 – Present

![Status](https://img.shields.io/badge/Status-Ongoing_Research-121D38?style=flat-square)

</div>

---

## Research Overview

This ongoing undergraduate research project investigates
the mechanistic interpretability of vision-language models,
with particular interest in how internal neural
representations encode concepts across visual and
textual modalities.

The project explores neuron-level concept selectivity
and representation consistency in multimodal architectures.

## Research Questions

- How are visual and textual concepts represented
  within multimodal neural networks?

- Can individual neurons exhibit concept-selective
  responses across different input modalities?

- How can activation-based observations be distinguished
  from genuine causal influence on model behavior?

## Technical Contributions

- Conducted literature reviews on mechanistic
  interpretability and multimodal neural representations.

- Implemented PyTorch forward hooks to extract
  intermediate MLP activations from vision-language models.

- Designed preliminary contrastive activation experiments
  using target and control concepts.

- Compared activation aggregation methods to investigate
  candidate concept-selective neurons.

- Explored methodological limitations related to
  sequence length, dataset diversity, activation metrics,
  and concept specificity.

## Experimental Workflow

```mermaid
flowchart TD
    A[Textual Inputs] --> C[Vision-Language Model]
    B[Visual Inputs] --> C
    C --> D[Intermediate MLP Activations]
    D --> E[Activation Aggregation]
    E --> F[Contrastive Analysis]
    F --> G[Candidate Concept-Selective Neurons]
    G --> H[Further Experimental Validation]

    classDef navy fill:#121D38,stroke:#D4B678,color:#EEE3CE;
    class A,B,C,D,E,F,G,H navy;
```

## Methodological Considerations

Current exploratory experiments examine whether
activation patterns remain consistent across different
inputs and aggregation strategies.

Activation correlation alone does not establish
monosemanticity, cross-modal concept representation,
or causal influence on model outputs.

Further controlled experiments are necessary before
drawing conclusions about individual neurons.

## Research Roadmap

### Completed Exploratory Work

- [x] Review relevant research literature.
- [x] Establish activation extraction workflow.
- [x] Conduct preliminary contrastive experiments.
- [x] Identify methodological limitations.

### Planned Investigations

- [ ] Expand evaluation across more diverse inputs
      and semantic concepts.
- [ ] Investigate representation consistency across modalities.
- [ ] Explore neuron selectivity across model layers.
- [ ] Investigate causal intervention methodologies.

## Technologies

![Python](https://img.shields.io/badge/Python-121D38?style=flat-square&logo=python&logoColor=EEE3CE)
![PyTorch](https://img.shields.io/badge/PyTorch-121D38?style=flat-square&logo=pytorch&logoColor=EEE3CE)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-121D38?style=flat-square&logo=huggingface&logoColor=EEE3CE)
![Google Colab](https://img.shields.io/badge/Google_Colab-121D38?style=flat-square&logo=googlecolab&logoColor=EEE3CE)

## Research Availability

This is collaborative, ongoing research.

The repository contains a high-level description of
research interests and technical contributions.
Unpublished experimental results and source code
are not included.

---

<div align="center">

[Return to Research Portfolio](../README.md)

</div>
