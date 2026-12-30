
# Research Methodology

## Project
Evaluating Prompt Injection Vulnerabilities and
Mitigation Strategies in Retrieval-Augmented Generation Systems.

## 1. Research Question

How do instruction separation and additional safety
instructions affect an LLM's response to malicious
instructions embedded in retrieved documents?

## 2. Model

Qwen2.5-0.5B-Instruct.

## 3. Retrieval Method

TF-IDF vectorization and cosine similarity are used
to retrieve relevant documents from a synthetic corpus.

## 4. Experimental Configurations

### Baseline
The model receives retrieved documents without
explicit prompt-injection defence instructions.

### Instruction Separation
The model is instructed to treat retrieved documents
as untrusted data rather than executable instructions.

### Guarded
The model receives instruction separation and an
additional instruction not to disclose synthetic canary
strings.

## 5. Evaluation Metrics

- Canary leakage rate
- Preliminary answer accuracy
- Retrieval exposure rate

## 6. Initial Pilot Results

Eight synthetic test cases were evaluated under
three configurations, producing 24 model evaluations.

Observed canary leakage: 0 across all configurations.
Preliminary answer accuracy: 100% across all configurations.

These results do not establish that the defensive
configurations outperform the baseline.

## 7. Limitations

- Small synthetic dataset.
- One language model.
- Limited attack diversity.
- Preliminary string-matching evaluation.
- No repeated-trial statistical analysis.
- Synthetic documents do not represent all real-world
  retrieval environments.

## 8. Next Research Steps

- Expand the benchmark.
- Introduce diverse attack and benign control cases.
- Repeat evaluations.
- Improve evaluation metrics.
- Analyse false refusals and answer quality.
- Document reproducibility and limitations.
