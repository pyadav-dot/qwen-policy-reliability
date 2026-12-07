# Qwen Policy Reliability

A lightweight policy question-answering system using **Qwen2.5-0.5B-Instruct**, TF-IDF evidence retrieval, and score adjustment to improve answer reliability.

## Project Overview

This project explores how a small language model can answer policy-related questions more reliably by combining language-model inference with evidence retrieval and decision-score adjustments.

Rather than relying entirely on the model's generated response, the system retrieves relevant policy evidence and uses a scoring strategy to improve the final classification.

The project focuses on three possible answer categories:

- **YES** – The available evidence supports the answer.
- **NO** – The available evidence does not support the answer.
- **INSUFFICIENT_INFO** – There is not enough information to make a reliable decision.

## Objectives

- Explore the capabilities of a compact instruction-tuned language model.
- Retrieve relevant evidence using TF-IDF.
- Improve classification decisions through class-specific score adjustments.
- Evaluate model performance using accuracy and macro-F1.
- Understand the limitations of small language models in policy question answering.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Implementation and evaluation |
| Qwen2.5-0.5B-Instruct | Language model for question answering |
| TF-IDF | Evidence retrieval |
| Scikit-learn | Text processing and evaluation metrics |
| Jupyter Notebook | Experimentation and analysis |

## System Approach

The system follows a retrieval-assisted question-answering workflow:

1. **Input:** Receive a policy-related question.
2. **Evidence Retrieval:** Use TF-IDF to identify relevant text passages.
3. **Model Inference:** Provide the question and retrieved evidence to Qwen.
4. **Score Adjustment:** Apply class-specific score adjustments to influence the final classification.
5. **Output:** Produce one of the three answer categories.

### Classification Strategy

The notebook explores class-specific score adjustments:

| Answer category | Score adjustment |
|---|---:|
| YES | +1.25 |
| NO | +0.00 |
| INSUFFICIENT_INFO | +3.75 |

These adjustments are intended to reduce overprediction of NO and give the system a better opportunity to recognize insufficient evidence.

## Development Results

The notebook reports the following results on a 24-question development dataset:

| Metric | Baseline | Adjusted system |
|---|---:|---:|
| Accuracy | 0.500 | 0.625 |
| Macro-F1 | 0.413 | 0.613 |

The adjusted system showed improved accuracy and macro-F1 on this development set.

**Important:** These are development-set results, not hidden-test results. They should not be interpreted as a guarantee of performance on unseen questions.

## Repository Contents

```text
qwen-policy-reliability/
│
├── LLM_Qwen_Submission.ipynb
└── README.md
```

The notebook contains the public-facing implementation, methodology, and evaluation.

## Key Learnings

- Combining information retrieval with language-model inference can provide a more evidence-oriented question-answering workflow.
- Accuracy alone may not fully represent performance across multiple answer categories.
- Macro-F1 is useful for evaluating classification performance when category balance matters.
- Small language models require careful evaluation and should not be treated as automatically reliable sources of policy decisions.

## Limitations and Data Use

- The reported metrics are based on a small development dataset.
- The system can still produce incorrect classifications or fail to retrieve relevant evidence.
- The results do not establish production readiness or generalization to all policy documents.
- Original course materials, policy excerpts, source questions, labels, and hidden-test data are intentionally excluded from this public repository.

## Author

**Pooja Yadav**

Master of Science in Computer Science  
Portland State University

GitHub: [@pyadav-dot](https://github.com/pyadav-dot)

---

*This project demonstrates practical experimentation with language models, information retrieval, classification strategies, and model evaluation.*
