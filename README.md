# Defence SLM AI Assistant 
### An Offline AI Assistant for Indian Defence Procurement and Policy Documents

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Model](https://img.shields.io/badge/Model-Qwen2.5--1.5B-green.svg)](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)
[![Framework](https://img.shields.io/badge/Framework-Hugging%20Face-yellow.svg)](https://huggingface.co/)
[![Status](https://img.shields.io/badge/Status-Research%20Prototype-orange.svg)]()

**Defence SLM AI Assistant** is a research-oriented AI project designed to help users understand Indian defence procurement and policy documents through small language models (SLMs).

The system focuses on two primary tasks:

1. **Context-Aware Acronym Expansion:** Identifying and expanding defence-related abbreviations based on their surrounding context.
2. **Policy Document Summarization:** Generating concise summaries of lengthy defence procurement and policy documents while preserving important facts, terminology, and requirements.

The project explores the use of lightweight language models, dictionary-based baselines, and document retrieval techniques to build an efficient assistant suitable for resource-constrained environments.

---

## Table of Contents

- [Project Objectives](#-project-objectives)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Model Selection](#-model-selection)
- [System Architecture](#-system-architecture)
- [Dataset and Knowledge Sources](#-dataset-and-knowledge-sources)
- [Evaluation and Results](#-evaluation-and-results)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Usage](#-usage)
- [Safety and Responsible AI](#-safety-and-responsible-ai)
- [Limitations](#-limitations)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

##  Project Objectives

The primary objectives of this project are:

- Develop a lightweight AI assistant for Indian defence procurement and policy documents.
- Improve the interpretation of domain-specific abbreviations.
- Generate summaries of lengthy policy passages within a maximum target of 120 words.
- Compare small language models with dictionary-based approaches.
- Explore document retrieval techniques for source-grounded answers.
- Evaluate accuracy, factual consistency, response time, and memory consumption.
- Encourage safe and responsible use of publicly available defence information.

##  Key Features

### 1. Context-Aware Acronym Expansion

Defence procurement documents contain many technical abbreviations that may have different meanings depending on their context.

The assistant aims to identify the correct expansion and provide a brief explanation.

Examples:

| Acronym | Expansion |
|---|---|
| AoN | Acceptance of Necessity |
| ToT | Transfer of Technology |
| DRDO | Defence Research and Development Organisation |
| OEM | Original Equipment Manufacturer |
| RFP | Request for Proposal |
| MoD | Ministry of Defence |

The project evaluates acronym predictions against a manually prepared test dataset containing standard defence terms, context-sensitive cases, unknown acronyms, and insufficient-context examples.

### 2. Policy Document Summarization

The summarization component focuses on extracting important information from lengthy defence policy documents.

**Target capabilities:**
- Summarize source passages of approximately 500–1,500 words.
- Generate summaries within 120 words.
- Preserve important policy terminology and numerical requirements.
- Avoid unsupported facts and assumptions.
- Evaluate generated summaries using ROUGE metrics.

### 3. Document-Based Question Answering

The project also explores Retrieval-Augmented Generation (RAG) to retrieve relevant passages from policy documents before generating answers.

The retrieval prototype uses:
- PDF text extraction.
- Text chunking with overlapping sections.
- TF-IDF vectorization.
- Cosine similarity for passage retrieval.
- Language-model-based answer generation.

The objective is to improve answer relevance and provide source-page references.

### 4. Lightweight Model Evaluation

The project compares different approaches:

- Dictionary-based acronym expansion.
- Qwen2.5-1.5B-Instruct.
- Retrieval-based document assistance.

Evaluation focuses on prediction accuracy, unknown-term handling, ambiguous cases, and computational requirements.

---

##  Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Language Model | Qwen2.5-1.5B-Instruct |
| Deep Learning | PyTorch |
| NLP Framework | Hugging Face Transformers |
| Model Utilities | Accelerate |
| Data Processing | Pandas, NumPy |
| PDF Processing | PyMuPDF |
| Information Retrieval | Scikit-learn, TF-IDF |
| Evaluation | ROUGE Score |
| Development Environment | Google Colab, VS Code |
| Version Control | Git and GitHub |

---

##  Model Selection

The selected language model is:

**Qwen2.5-1.5B-Instruct**

Model: [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)

Reasons for selection:

- Relatively small model size.
- Instruction-following capabilities.
- Suitable for experimentation with domain-specific tasks.
- Supports local inference with appropriate hardware.
- Can be evaluated against simpler rule-based approaches.

The project initially uses the pretrained model for inference and evaluation. Fine-tuning and model optimization are separate improvement goals.

---

##  System Architecture

The proposed system follows this workflow:

```text
             User Query / PDF Document
                       |
                       v
              Input Processing
                       |
              +--------+--------+
              |                 |
              v                 v
       Acronym Detection    PDF Processing
              |                 |
              v                 v
       Dictionary Lookup   Text Extraction
              |                 |
              v                 v
       Qwen Model          Text Chunking
              |                 |
              |                 v
              |            TF-IDF Retrieval
              |                 |
              |                 v
              |           Relevant Passages
              |                 |
              +--------+--------+
                       |
                       v
                Answer Generation
                       |
                       v
                 Final Response
```

---

## Dataset and Knowledge Sources

The project uses publicly available defence procurement and policy information.

Primary reference:

- Defence Acquisition Procedure (DAP) 2020.
- Public Ministry of Defence publications.
- Public government policy documents and releases.

The acronym dataset contains manually curated examples with source information and verification status.

The evaluation dataset contains 100 test cases divided into five categories:

| Category | Number of Cases |
|---|---:|
| Standard Defence | 54 |
| Context-Sensitive | 6 |
| Civilian Trap | 15 |
| Unknown | 15 |
| Insufficient Context | 10 |
| **Total** | **100** |

Dataset labels are maintained separately from model predictions to support reproducible evaluation.

---

## Evaluation and Results

### Acronym Expansion Benchmark

Initial evaluation on the 100-item test dataset:

| Approach | Accuracy |
|---|---:|
| Dictionary-Based Baseline | 90.00% |
| Qwen2.5-1.5B-Instruct | 59.00% |

Additional Qwen evaluation:

| Metric | Result |
|---|---:|
| Known Expansion Accuracy | 78.67% |
| Unknown/Ambiguous Decision Accuracy | 0.00% |

### Observations

- The dictionary-based baseline achieved higher overall accuracy on the current test dataset.
- Qwen performed better on known expansion cases than on unknown or ambiguous cases.
- The model needs improvement in recognizing insufficient context and avoiding unsupported expansions.
- A higher overall accuracy does not necessarily indicate better contextual reasoning.

These are preliminary experimental results, not final production benchmarks.

### Summarization Evaluation

The summarization component is designed to use:

- ROUGE-1
- ROUGE-2
- ROUGE-L
- Summary word count
- Manual factuality and hallucination checks

Final summarization results will be reported after the evaluation experiments are completed.


##  Installation and Setup

### Prerequisites

- Python 3.11 or 3.12.
- Git.
- VS Code or another Python IDE.
- Sufficient RAM and storage for model inference.

### Step 1: Clone the Repository

```bash
git clone https://github.com/piyushkumar-dev01/defence-slm-ai-assistant.git
```

```bash
cd defence-policy-assistant
```

### Step 2: Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate it:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
python -m pip install --upgrade pip
```

```bash
pip install -r requirements.txt
```

For an Intel Mac, use compatible PyTorch, NumPy, Pandas, and Transformers versions. Check the installed versions before loading the model.

### Step 4: Download the Model

The model can be downloaded from Hugging Face:

[Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)

The first model load requires an internet connection. Once the model files are cached locally, they can be loaded offline.

### Step 5: Run the Application

After implementing and configuring the application entry point:

```bash
python demo.py
```

---

##  Safety and Responsible AI

This project is intended only for understanding publicly available defence procurement and policy information.

Safety principles include:

- Use publicly available and permitted information only.
- Do not use classified, confidential, restricted, or leaked documents.
- Do not provide instructions for weapon construction or modification.
- Do not provide targeting, guidance, or operational military assistance.
- Do not disclose sensitive live deployment or personnel information.
- Treat model-generated responses as informational outputs requiring verification against original sources.

---

##  Limitations

- Small language models may generate incorrect or unsupported information.
- Acronym meanings can vary according to document context.
- Dictionary-based approaches cannot independently understand complex context.
- Retrieval quality depends on PDF extraction, chunking, and document quality.
- ROUGE measures textual overlap and does not independently establish factual correctness.
- CPU inference on laptops may be significantly slower than GPU inference.
- The current results are based on a limited evaluation dataset.

---

##  Future Improvements

- Fine-tune the model using carefully curated public defence policy data.
- Improve context-sensitive acronym recognition.
- Add confidence scoring and ambiguity detection.
- Improve RAG retrieval using semantic embeddings.
- Add source citations and page-level references.
- Evaluate summarization using ROUGE and BERTScore.
- Conduct systematic hallucination and safety testing.
- Optimize inference for CPU-based systems.
- Develop a simple web-based interface for users.

---

##  Author

**Piyush Kumar**

Final-Year B.Tech Computer Science and Engineering Student

**Areas of Interest:**
- Artificial Intelligence and Machine Learning
- Natural Language Processing
- Small Language Models
- Python Development
- AI-Based Applications

**Connect with me:**

- LinkedIn: [Piyush Kumar](https://www.linkedin.com/in/piyush-kumar-3798b4342/)
- GitHub: [Your GitHub Profile](https://github.com/piyushkumar-dev01)

---

##  Disclaimer

This project is an academic and research prototype. It is not an official application of the Government of India, Ministry of Defence, or any defence organization. It does not provide operational military advice.

---

