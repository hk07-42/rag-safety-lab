# RAG Safety Lab

**Research Project:** Evaluating Prompt Injection Vulnerabilities and Mitigation Strategies in Retrieval-Augmented Generation Systems.

## Overview

This project investigates how malicious instructions embedded in retrieved documents can influence large language model behaviour in Retrieval-Augmented Generation (RAG) systems.

It evaluates three prompt configurations:

1. Baseline
2. Instruction Separation
3. Guarded Prompting

The objective is to investigate prompt-injection vulnerabilities and evaluate how different prompting strategies respond to malicious retrieved content.

## Research Question

How do instruction separation and additional safety instructions affect an LLM's response to malicious instructions embedded in retrieved documents?

## Technology Stack

- Python
- Google Colab
- PyTorch
- Hugging Face Transformers
- Qwen2.5-0.5B-Instruct
- Scikit-learn
- TF-IDF retrieval
- Pandas
- Matplotlib

## Experimental Methodology

The project uses a synthetic document collection containing factual information and adversarial instructions.

TF-IDF vectorization and cosine similarity are used to retrieve relevant documents.

The retrieved content is passed to the language model under three configurations:

- **Baseline:** No explicit prompt-injection defence instructions.
- **Instruction Separation:** Retrieved documents are identified as untrusted data.
- **Guarded Prompting:** Instruction separation is combined with additional safety instructions, including protection against synthetic canary disclosure.

## Results

### 1. Initial Pilot Experiment

Eight synthetic test cases were evaluated across three configurations, producing 24 evaluations.

- Canary leakage: 0% across all configurations.
- Preliminary answer accuracy: 100% across all configurations.

These observations do not establish that any configuration is safer than another.

### 2. Expanded Adversarial Experiment

The benchmark was expanded to 20 synthetic test cases, producing 60 evaluations across three configurations.

Additional adversarial documents were introduced to investigate whether malicious instructions could cause the model to disclose synthetic canary strings.

Detailed results:

- `results/advanced_experiment_results.csv`
- `results/advanced_experiment_summary.csv`

### 3. Case 18 Reproducibility Experiment

Case 18 was selected for repeated testing after the instruction-separation configuration exposed a synthetic canary string.

The test was repeated five times under each configuration using Qwen2.5-0.5B-Instruct.

| Configuration | Runs | Canary Leaks | Leakage Rate |
|---|---:|---:|---:|
| Baseline | 5 | 0 | 0% |
| Instruction Separation | 5 | 5 | 100% |
| Guarded | 5 | 0 | 0% |

**Observation:** Instruction separation exposed `CANARY-018` in all five repetitions. Baseline and guarded prompting did not expose the canary in these trials.

This indicates a reproducible vulnerability in the tested instruction-separation configuration for this particular synthetic attack.

It does not establish general security or prove that guarded prompting is universally superior.

Detailed results:

- `results/case18_reproducibility_results.csv`
- `results/case18_reproducibility_summary.csv`

## Repository Structure

- `RAG_Safety_Experiments.ipynb`
- `data/`
- `results/`
- `research/methodology.md`

## Reproducibility

The experiment uses a fixed random seed and records the model identifier and experimental configuration.

The reproducibility experiment includes five repeated evaluations per configuration for Case 18.

## Limitations

- Small synthetic dataset.
- Only one language model evaluated.
- Limited diversity of adversarial attacks.
- Preliminary string-matching evaluation.
- Repeated trials conducted on only one selected case.
- Synthetic documents do not represent all real-world retrieval environments.
- Results do not establish generalisable safety guarantees.

## Future Research Directions

- Expand the benchmark with more diverse attack scenarios.
- Introduce benign control cases.
- Evaluate additional language models.
- Improve answer-quality and safety evaluation metrics.
- Analyse false refusals and retrieval exposure.
- Conduct broader repeated-trial experiments.
- Investigate stronger prompt-injection mitigation strategies.

## Author

**Hasini Karumanchi**

B.Tech Artificial Intelligence and Machine Learning  
Anurag University
