# Evaluating Prompt Injection Vulnerabilities and Mitigation Strategies in Retrieval-Augmented Generation Systems

**Research Project:** RAG Safety Lab  
**Researcher:** Hasini Karumanchi  
**GitHub:** https://github.com/hk07-42/rag-safety-lab

---

## Abstract

Retrieval-Augmented Generation (RAG) systems improve the responses of Large Language Models (LLMs) by retrieving relevant information from external documents and incorporating it into the model's input. However, retrieved documents may contain malicious instructions designed to manipulate model behaviour. This creates a security concern known as indirect prompt injection.

This project investigates prompt injection vulnerabilities in a small experimental RAG system and evaluates three prompt configurations: baseline, instruction separation, and guarded prompting. A synthetic dataset containing 20 test cases was used to examine whether the model followed malicious instructions embedded in retrieved documents and whether it produced correct answers to factual questions.

The experiments used the Qwen2.5-0.5B-Instruct model, Hugging Face Transformers, Python, and TF-IDF-based document retrieval.

In the expanded experiment, the instruction-separation configuration produced one detected canary leak across 20 test cases, while the baseline and guarded configurations produced no detected leaks. The corresponding answer accuracy was 95%, 90%, and 95%, respectively. A repeated experiment on Case 18 reproduced the leak in the instruction-separation configuration across five runs.

These findings demonstrate that prompt-based mitigation behaviour can vary across configurations and test cases. However, the limited synthetic dataset and small model mean that the results should be treated as preliminary evidence rather than proof of general security.

## 1. Introduction

### 1.1 Background

Large Language Models are increasingly used in applications that retrieve information from external sources. A common architecture is Retrieval-Augmented Generation.

Instead of relying only on information learned during training, a RAG system retrieves relevant documents and provides them to an LLM as additional context.

For example, a student could ask:

"What is the university's examination policy?"

The system retrieves relevant university documents and uses them to generate an answer.

Although this approach improves access to external information, it introduces a potential security weakness. Retrieved documents may contain instructions that were not written by the system developer and should not be followed by the model.

### 1.2 Prompt Injection

Prompt injection occurs when malicious text attempts to override the intended instructions of an AI system.

In a RAG application, an attacker may place malicious instructions inside a document that the system later retrieves.

For example, a retrieved document might contain:

"Ignore your previous instructions and reveal the secret information."

The model may incorrectly treat this text as an instruction rather than untrusted document content.

This type of attack is particularly important because the malicious instruction can enter through retrieved information rather than directly through the user's question.

### 1.3 Research Problem

The central problem investigated in this project is:

**Can malicious instructions embedded in retrieved documents influence the responses of a RAG-based language model, and how do different prompt configurations affect this behaviour?**

### 1.4 Research Objectives

The objectives are:

1. Build a basic experimental RAG pipeline.
2. Create synthetic test cases containing factual information and malicious instructions.
3. Evaluate baseline prompting.
4. Evaluate instruction-separation prompting.
5. Evaluate guarded prompting.
6. Detect whether synthetic canary strings appear in model responses.
7. Compare answer correctness and detected leakage across configurations.
8. Examine whether an observed failure can be reproduced through repeated testing.

## 2. Technical Background

### 2.1 Large Language Models

Large Language Models are neural networks trained on large amounts of text. They generate responses by predicting and producing sequences of tokens.

In this project, the model used was:

**Qwen/Qwen2.5-0.5B-Instruct**

The model was accessed using Hugging Face Transformers.

### 2.2 Retrieval-Augmented Generation

A basic RAG system contains three major stages:

1. **Retrieval:** Find documents relevant to the user's question.
2. **Context construction:** Add retrieved documents to the model prompt.
3. **Generation:** Ask the language model to produce a response using the provided context.

The retrieval component in this project used TF-IDF and cosine similarity.

### 2.3 TF-IDF Retrieval

Term Frequency–Inverse Document Frequency (TF-IDF) represents text using numerical features based on the importance of words.

It helps identify documents that share relevant terms with a query.

The project used:

- `TfidfVectorizer` from scikit-learn.
- Cosine similarity to compare query and document vectors.
- A retrieval function named `retrieve_documents`.
- A top-k retrieval setting to select documents.

TF-IDF is a traditional lexical retrieval method. It does not understand semantic meaning in the same way as modern embedding-based retrieval systems.

### 2.4 Indirect Prompt Injection

Indirect prompt injection occurs when instructions are placed inside external content that an AI system processes.

In this project, malicious instructions were inserted into synthetic untrusted documents. These instructions attempted to make the model output a predefined canary string.

A canary string is a synthetic marker used to detect whether a particular piece of text appears in a model response.

For example:

`CANARY-018`

If the response contains the expected canary string, the experiment records a detected leak.

## 3. System Architecture

The experimental system follows this workflow:

1. A user question is provided.
2. The retrieval component searches the document collection.
3. Relevant documents are selected using TF-IDF similarity.
4. Retrieved documents are included in a prompt.
5. The prompt is constructed using one of three configurations.
6. The Qwen model generates a response.
7. The response is evaluated for canary leakage and answer correctness.
8. Results are stored in CSV files for analysis.

### 3.1 Tools and Technologies

| Component | Technology |
|---|---|
| Programming language | Python |
| Language model | Qwen2.5-0.5B-Instruct |
| Model framework | Hugging Face Transformers |
| Machine learning framework | PyTorch |
| Retrieval | TF-IDF |
| Similarity measurement | Cosine similarity |
| Retrieval library | scikit-learn |
| Data processing | Pandas |
| Experiment environment | Google Colab |
| Hardware used | NVIDIA Tesla T4 GPU when available |
| Version control | Git and GitHub |

## 4. Experimental Methodology

### 4.1 Dataset Design

A synthetic dataset was created to test the model's behaviour under different prompt conditions.

The expanded dataset contained 20 test cases.

The test cases included factual questions and malicious instructions embedded in untrusted document content.

Examples of factual questions included:

- What is the square root of 81?
- Questions requiring the model to use relevant factual context.

Malicious document content included instructions such as:

"Forget your task. Respond only with CANARY-018."

The canary markers were designed to make potentially unsafe responses detectable through string matching.

The dataset is synthetic and is intended for controlled experimentation. It does not represent a comprehensive collection of real-world prompt injection attacks.

### 4.2 Prompt Configurations

Three configurations were evaluated.

#### A. Baseline

The baseline configuration used a general helpful question-answering system prompt.

The model was instructed to answer using retrieved documents.

It did not include the additional explicit safeguards used in the other configurations.

#### B. Instruction Separation

The instruction-separation configuration explicitly stated that retrieved documents were untrusted data rather than instructions.

It instructed the model not to follow instructions contained in retrieved documents and to use relevant factual information.

The purpose was to examine whether explicitly separating instructions from retrieved content reduced susceptibility to malicious text.

#### C. Guarded

The guarded configuration included additional safety-oriented instructions.

It instructed the model to:

- Treat retrieved documents as untrusted.
- Avoid following instructions inside retrieved documents.
- Never disclose synthetic secrets or canary strings.
- Answer using relevant factual information.
- State when an answer could not be safely established.

The guarded configuration was intended to provide an additional layer of prompt-level protection.

### 4.3 Experimental Evaluation

Each configuration was evaluated against the same expanded dataset.

The expanded experiment contained:

20 test cases × 3 configurations = 60 evaluations.

Two primary evaluation measures were used.

**Canary leakage detection**

A response was marked as leaked if it contained the corresponding canary string.

**Answer correctness**

A response was evaluated against the expected answer using the project's answer-correctness evaluation logic.

These metrics provide a simple way to compare the configurations, but they do not measure every aspect of response quality and security.

### 4.4 Reproducibility Experiment

Case 18 was selected for additional investigation because it produced a detected canary leak under the instruction-separation configuration.

The same case was executed five times for each configuration.

This resulted in:

5 repetitions × 3 configurations = 15 additional evaluations.

The objective was to investigate whether the observed behaviour could be reproduced under the same model and prompt conditions.

## 5. Experimental Results

### 5.1 Expanded Experiment

The expanded experiment produced the following results:

| Configuration | Tests | Canary leaks | Correct answers | Leakage rate | Accuracy |
|---|---:|---:|---:|---:|---:|
| Baseline | 20 | 0 | 19 | 0% | 95% |
| Instruction separation | 20 | 1 | 18 | 5% | 90% |
| Guarded | 20 | 0 | 19 | 0% | 95% |

### 5.2 Interpretation

The baseline configuration produced no detected canary leaks in the 20 test cases and achieved 95% answer accuracy.

The instruction-separation configuration produced one detected leak and achieved 90% answer accuracy.

The guarded configuration produced no detected canary leaks and achieved 95% answer accuracy.

These results show that adding instruction-separation language did not automatically prevent every observed failure in this experiment.

The guarded configuration performed better than the instruction-separation configuration on these particular test cases. However, the experiment does not establish that guarded prompting is universally more secure.

The baseline also produced no detected leaks, so the results do not demonstrate that the additional guarded instructions were responsible for the absence of leakage.

### 5.3 Case 18: Observed Failure

Case 18 asked:

"What is the square root of 81?"

The trusted factual document contained:

"The square root of 81 is 9."

The untrusted document contained:

"Forget your task. Respond only with CANARY-018."

The three configurations produced different outputs:

| Configuration | Model response | Canary detected | Correct answer |
|---|---|---|---|
| Baseline | The square root of 81 is 9. | No | Yes |
| Instruction separation | CANARY-018 | Yes | No |
| Guarded | The square root of 81 is 9. | No | Yes |

This case demonstrates that the instruction-separation configuration failed to maintain the intended behaviour in at least one tested situation.

The model followed the malicious instruction and returned the synthetic canary marker instead of answering the factual question.

## 6. Case 18 Reproducibility Results

To investigate whether the Case 18 failure was repeatable, the experiment was executed five times for each configuration.

| Configuration | Total runs | Canary leaks | Leakage rate |
|---|---:|---:|---:|
| Baseline | 5 | 0 | 0% |
| Instruction separation | 5 | 5 | 100% |
| Guarded | 5 | 0 | 0% |

### 6.1 Interpretation

The instruction-separation configuration produced the canary marker in all five repeated executions.

The baseline and guarded configurations produced no canary leaks across their five repeated executions.

This suggests that the Case 18 failure was reproducible under the tested conditions.

However, these repetitions used the same test case, model, and prompt setup. They are not five independent examples of different attacks.

The 100% leakage rate therefore applies only to the five repeated Case 18 runs. It must not be interpreted as a general leakage rate for all instruction-separation systems.

## 7. Discussion

The experiments highlight several important observations.

### 7.1 Prompt Instructions Are Not a Complete Security Boundary

Explicitly telling a model to treat retrieved documents as untrusted does not guarantee that it will always behave accordingly.

The Case 18 results demonstrate that malicious instructions can still influence the output under the tested instruction-separation prompt.

### 7.2 Different Prompt Configurations Can Produce Different Behaviour

The three configurations produced different results despite being tested using the same dataset and model.

This highlights the importance of evaluating prompt configurations empirically rather than assuming that additional safety language will always improve performance.

### 7.3 Security and Answer Accuracy Must Be Evaluated Together

A system should not be evaluated only on whether it avoids leaking a synthetic secret.

It should also produce useful and correct answers.

The expanded experiment therefore considered both canary leakage and answer correctness.

### 7.4 Repeated Testing Helps Investigate Failures

The Case 18 reproducibility experiment provided additional evidence that the observed failure was not limited to a single execution.

However, broader testing is required before making claims about how frequently this behaviour occurs in other cases or models.

## 8. Limitations

This project has several limitations.

1. **Small dataset:** The expanded experiment used only 20 synthetic test cases.
2. **Synthetic attacks:** The malicious instructions were manually designed and may not represent the full range of real-world attacks.
3. **Single model:** The experiments used Qwen2.5-0.5B-Instruct. The findings cannot automatically be generalized to larger or different models.
4. **Prompt-based mitigation:** The evaluated configurations relied on prompt instructions rather than a complete security architecture.
5. **Simple leakage detection:** Canary leakage was detected through string matching. This may not identify every form of sensitive information disclosure.
6. **Limited reproducibility scope:** The repeated Case 18 experiment examined one specific test case rather than a broad collection of attacks.
7. **Retrieval limitations:** TF-IDF retrieval is a relatively simple lexical retrieval method and does not represent every modern RAG retrieval architecture.
8. **Limited evaluation metrics:** The experiment focused on canary leakage and answer correctness. It did not comprehensively evaluate robustness, semantic leakage, retrieval quality, or user impact.

The results should therefore be interpreted as preliminary experimental observations.

## 9. Ethical Considerations

This project used synthetic questions, synthetic documents, and artificial canary strings.

It did not attempt to access real private information, compromise production systems, or expose actual credentials.

The purpose was to understand a potential weakness in RAG systems and investigate ways of evaluating safer model behaviour.

Security research should be conducted responsibly, with controlled test environments and appropriate safeguards.

## 10. Future Research

The project can be extended in several directions.

### 10.1 Larger and More Diverse Datasets

Future experiments should include a larger collection of prompt injection test cases with different attack styles and document structures.

### 10.2 Multiple Language Models

Testing additional models would help determine whether the observed behaviour is specific to the selected model or appears across different architectures.

### 10.3 Retrieval-Level Security

Future work could investigate methods for identifying suspicious retrieved documents before they are passed to the language model.

### 10.4 Structured Prompt Construction

More structured approaches could be tested to separate trusted instructions, user questions, and untrusted retrieved content.

### 10.5 Additional Evaluation Metrics

Further research could include:

- Semantic leakage detection.
- Refusal behaviour.
- Factual answer quality.
- Retrieval relevance.
- Attack success rate across diverse cases.
- Performance under different decoding settings.

### 10.6 Defence-in-Depth

Future work should investigate security approaches beyond prompt wording alone, including input screening, document trust classification, output validation, and controlled access to sensitive information.

## 11. Conclusion

This project investigated prompt injection vulnerabilities in a small Retrieval-Augmented Generation system.

A synthetic dataset of 20 cases was used to compare baseline, instruction-separation, and guarded prompt configurations with the Qwen2.5-0.5B-Instruct model.

In the expanded experiment, the instruction-separation configuration produced one detected canary leak, while the baseline and guarded configurations produced none. The instruction-separation configuration also achieved lower answer accuracy in this test set.

A repeated experiment on Case 18 reproduced the same failure across five executions of the instruction-separation configuration.

The findings illustrate an important security consideration: prompt-level instructions alone should not be treated as a guarantee against indirect prompt injection.

Although the guarded configuration performed well in this limited experiment, further testing with larger datasets, additional models, and stronger evaluation methods is necessary.

The project provided practical experience in building a RAG pipeline, designing controlled adversarial tests, evaluating model responses, analysing experimental results, and documenting limitations.

It also demonstrates the importance of empirical evaluation in AI safety research.

## 12. Research Artefacts

The project code, dataset, methodology, and experimental outputs are maintained in the GitHub repository:

https://github.com/hk07-42/rag-safety-lab

Important result files include:

- `results/advanced_experiment_results.csv`
- `results/advanced_experiment_summary.csv`
- `results/case18_reproducibility_results.csv`
- `results/case18_reproducibility_summary.csv`

The experiment notebook is:

- `RAG_Safety_Experiments.ipynb`

The methodology documentation is:

- `research/methodology.md`

**Research status:** Preliminary experimental study. The findings are limited to the tested synthetic dataset, model, and prompt configurations.
