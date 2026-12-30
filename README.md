
# RAG Safety Lab

**Research project:** Evaluating Prompt Injection
Vulnerabilities and Mitigation Strategies in RAG Systems.

## Overview

This project investigates how malicious instructions
embedded in retrieved documents can influence
large language model behaviour.

It compares three configurations:

1. Baseline
2. Instruction Separation
3. Guarded Prompting

## Technology

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- Qwen2.5-0.5B-Instruct
- Scikit-learn
- TF-IDF retrieval
- Pandas and Matplotlib

## Initial Pilot

Eight synthetic test cases were evaluated across
three configurations (24 evaluations).

The initial pilot recorded zero canary disclosures
and 100% preliminary answer accuracy in all three
configurations.

These are preliminary observations, not proof of
system safety or defence effectiveness.

## Repository Structure

- `RAG_Safety_Experiments.ipynb`
- `data/`
- `results/`
- `research/methodology.md`

## Reproducibility

The experiment uses a fixed random seed and records
the model identifier and experimental configuration.

## Limitations

This is an exploratory student research project.
Its synthetic benchmark and preliminary metrics
do not establish generalisable safety guarantees.

## Author

Hasini Karumanchi
B.Tech Artificial Intelligence and Machine Learning
Anurag University
