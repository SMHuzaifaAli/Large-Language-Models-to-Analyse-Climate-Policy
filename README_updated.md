# Using LLMs to Analyse Climate Policy: Opportunities, Biases, and Governance Risks

This repository contains the executed notebooks, generated figures, result tables, report files, and scientific poster for the final project:

**Using LLMs to Analyse Climate Policy: Opportunities, Biases, and Governance Risks**

Module: **AI, Power & Responsibility – Governing Intelligent Systems for Sustainability**

The project audits LLM-assisted and NLP-based climate policy analysis using the **ClimatePolicyRadar/all-document-text-data** dataset. The main goal is to understand how automated analysis can support climate policy interpretation while also identifying risks such as framing bias, weakly supported claims, vulnerable-group representation loss, semantic drift, and thematic clustering uncertainty.

---

## Project Overview

Climate policy documents are often long, technical, and difficult to compare across countries. Large language models and NLP methods can help summarize, simplify, and organize these documents. However, automated summaries may also omit important themes, shift the meaning of the original text, or underrepresent vulnerable groups.

This project builds a reproducible audit workflow to evaluate both the **opportunities** and **risks** of LLM-assisted climate policy analysis.

The project focuses on five research questions:

1. Framing divergence in automated summaries.
2. Greenwashing-like or weakly supported claim detection.
3. Vulnerable group representation in summaries.
4. Semantic drift between original documents and simplified summaries.
5. Embedding-based clustering of climate policy documents.

---

## Dataset

Dataset used:

**ClimatePolicyRadar/all-document-text-data**

Dataset source:

[https://huggingface.co/datasets/ClimatePolicyRadar/all-document-text-data](https://huggingface.co/datasets/ClimatePolicyRadar/all-document-text-data)

The dataset contains climate-related documents such as:

- Climate laws
- National climate policies
- Nationally Determined Contributions
- Adaptation plans
- Mitigation strategies
- International submissions
- Climate governance documents

The original dataset is stored at text-block level. Therefore, the notebooks reconstruct complete documents by grouping text blocks using `document_id` and sorting them by `text_block.index`.

The final analysis was run on a reconstructed sample of **85 climate policy documents**. The results are suitable for exploratory academic analysis, but they should not be interpreted as final global conclusions across the full dataset.

---

## Research Questions

### RQ1: Framing Divergence

**How do automated summaries change the thematic framing of climate policy documents across countries?**

This experiment compares original climate policy documents with automated summaries across five themes:

- Economic bias
- Equity omission
- Technology optimism
- Adaptation omission
- Mitigation framing

Main finding:

**Adaptation omission was the dominant divergence category in most countries.**

Outputs:

- `RQ1_bias_heatmap.pdf`
- `RQ1_country_bias_table.csv`

---

### RQ2: Greenwashing-like Claim Detection

**Can heuristic or LLM-style methods detect greenwashing-like or weakly supported claims in climate policy documents?**

In this project, **greenwashing-like claims** refer to climate-policy statements that sound positive but may be vague, weakly supported, or lacking measurable targets, timelines, implementation details, or evidence.

Methods compared:

- Rule baseline
- Keyword baseline
- NLP/LLM-style heuristic

Main finding:

**The NLP/LLM-style method performed best**, achieving the highest macro F1 score compared with the rule-based and keyword-based baselines.

Outputs:

- `RQ2_greenwashing_performance.pdf`
- `RQ2_greenwashing_claims_table.csv`
- `RQ2_greenwashing_performance_table.csv`

---

### RQ3: Vulnerable Group Representation

**Do automated summaries preserve the representation of vulnerable groups in climate policy documents?**

This experiment checks whether references to vulnerable groups remain visible after summarization. Instead of relying only on raw mention counts, the final method uses **normalized representation share**, which avoids misleading comparisons between long original documents and shorter summaries.

Main finding:

**Vulnerable group representation was broadly preserved.** The latest results show a small average increase from approximately **39.12%** in original documents to approximately **40.81%** in summaries.

Outputs:

- `RQ3_normalized_representation_share.pdf`
- `RQ3_vulnerable_representation_share_table.csv`
- `RQ3_country_representation_share_summary.csv`

---

### RQ4: Semantic Drift

**How much semantic drift occurs between original climate policy documents and simplified summaries?**

This experiment evaluates whether simplified summaries preserve the meaning of the original policy documents. Sentence-BERT embeddings are used to calculate cosine similarity between the original document text and simplified summaries.

Main finding:

**Semantic drift was present but manageable.** The latest results show:

- Average semantic similarity: approximately **0.688**
- Average semantic drift: approximately **0.312**
- Average fact omission rate: approximately **29.03%**
- Average unsupported claim rate: approximately **0.74%**

Outputs:

- `RQ4_semantic_drift.pdf`
- `RQ4_country_semantic_drift_bar.pdf`
- `RQ4_similarity_histogram.pdf`
- `RQ4_hallucination_distortion_table.csv`
- `RQ4_country_semantic_drift_summary.csv`
- `RQ4_summary_statistics.csv`

Note: If only `RQ4_semantic_drift.pdf` is included in the repository, it represents the semantic preservation / similarity curve. If the poster uses the title **Semantic Drift by Country**, the country-level bar chart should also be included.

---

### RQ5: Embedding-Based Policy Clustering

**Can climate policy documents be clustered into meaningful thematic groups using document embeddings?**

This experiment uses Sentence-BERT embeddings, K-Means clustering, TF-IDF keyword extraction, and UMAP visualization to identify semantic clusters of climate policy documents.

Main finding:

**Climate policy documents formed five meaningful semantic clusters**, showing that embeddings can reveal thematic policy groups across countries.

Outputs:

- `RQ5_policy_clusters.pdf`
- `RQ5_cluster_characteristics_table.csv`
- `RQ5_document_cluster_assignments.csv`

---

## Repository Structure

Recommended repository structure:

```text
Climate-Policy-LLM-Analysis/
│
├── README.md
│
├── notebooks/
│   ├── RQ1_bias_across_countries.ipynb
│   ├── RQ2_greenwashing_like_claims.ipynb
│   ├── RQ3_vulnerable_communities.ipynb
│   ├── RQ4_semantic_drift.ipynb
│   ├── RQ5_embedding_clusters.ipynb
│   └── Merged_RQ1_to_RQ5_No_Google_Drive_GitHub_Safe.ipynb
│
├── figures/
│   ├── RQ1_bias_heatmap.pdf
│   ├── RQ2_greenwashing_performance.pdf
│   ├── RQ3_normalized_representation_share.pdf
│   ├── RQ4_semantic_drift.pdf
│   ├── RQ4_country_semantic_drift_bar.pdf
│   ├── RQ4_similarity_histogram.pdf
│   ├── RQ5_policy_clusters.pdf
│   └── workflow_diagram.pdf
│
├── tables/
│   ├── RQ1_country_bias_table.csv
│   ├── RQ2_greenwashing_claims_table.csv
│   ├── RQ2_greenwashing_performance_table.csv
│   ├── RQ3_vulnerable_representation_share_table.csv
│   ├── RQ3_country_representation_share_summary.csv
│   ├── RQ4_hallucination_distortion_table.csv
│   ├── RQ4_country_semantic_drift_summary.csv
│   ├── RQ4_summary_statistics.csv
│   ├── RQ5_cluster_characteristics_table.csv
│   └── RQ5_document_cluster_assignments.csv
│
├── poster/
│   ├── Climate_Policy_documents_LLM_Analysis_Research_Poster.pdf
│   └── poster_source_link.txt
│
├── report/
│   ├── IEEE_Report.pdf
│   └── main.tex
│
└── dataset/
    └── dataset_link.txt
```

---

## How to Run the Notebooks

The notebooks were executed in **Google Colab**.

### Step 1: Open a notebook in Colab

Upload any notebook from the `notebooks/` folder to Google Colab.

### Step 2: Use GPU if available

Go to:

```text
Runtime → Change runtime type → Hardware accelerator → T4 GPU
```

A GPU is helpful for embedding generation, especially in RQ4 and RQ5.

### Step 3: Install dependencies

Each notebook installs the required dependencies automatically.

Main libraries used:

```python
datasets
huggingface_hub
sentence-transformers
umap-learn
scikit-learn
pandas
numpy
matplotlib
tqdm
```

### Step 4: Login to Hugging Face

The dataset may require Hugging Face authentication.

Use:

```python
from huggingface_hub import login
login()
```

or the safer hidden-input version:

```python
from huggingface_hub import login
from getpass import getpass

hf_token = getpass("Paste your Hugging Face READ token here: ")
login(token=hf_token, add_to_git_credential=False)
```

Do not write the token directly inside the notebook.

### Step 5: Run the dataset loader

The dataset loader reconstructs complete policy documents from text blocks. After it finishes, it creates a dataframe called:

```python
df
```

The same `df` is used across RQ1 to RQ5 if all experiments are executed in the same Colab session.

### Step 6: Run RQ1 to RQ5

Run the methodology cells for each research question. Output figures and tables are saved inside the `outputs/` folder.

---

## Generated Outputs

The project generates two main types of outputs:

### PDF Figures

These are used in the report and poster:

- RQ1 heatmap
- RQ2 claim detection performance chart
- RQ3 vulnerable group representation chart
- RQ4 semantic drift / preservation charts
- RQ5 UMAP cluster visualization
- Workflow diagram

### CSV Tables

These include:

- Country-wise framing divergence
- Claim detection results and performance metrics
- Vulnerable group representation summaries
- Semantic drift and omission statistics
- Cluster characteristics and document assignments

---

## Key Findings

The main findings from the experiments are:

1. **Adaptation framing was frequently underrepresented** in automated summaries. In RQ1, adaptation omission was the dominant divergence category for most countries.
2. **NLP/LLM-style heuristics performed best** for detecting greenwashing-like or weakly supported claims, achieving the highest macro F1 score compared with rule-based and keyword-based baselines.
3. **Vulnerable group representation was broadly preserved** when normalized representation share was used. The latest results show a small average increase from approximately **39.12%** in original documents to **40.81%** in summaries.
4. **Semantic drift was present but manageable**, with an average semantic similarity of approximately **0.688** and average semantic drift of approximately **0.312**. The unsupported claim rate remained low at approximately **0.74%**.
5. **Climate policy documents formed five meaningful semantic clusters**, showing that embeddings can reveal thematic policy groups across countries.

---

## Important Notes and Limitations

This project is an exploratory university research project. The results should not be interpreted as final global conclusions about all climate policy documents or all large language models.

Main limitations:

- The experiment used a reconstructed sample of **85 climate policy documents** for Colab execution.
- Some methods use heuristic labels and keyword dictionaries.
- The summaries are automated/extractive or LLM-style rather than fully human-validated expert summaries.
- Human expert annotation was not used for final validation.
- Cluster labels are interpreted from TF-IDF keywords and should be validated by domain experts.
- The analysis focuses on reproducibility and responsible AI auditing rather than production-level policy evaluation.

---

## Poster and Report

The final scientific poster presents:

- Motivation
- Dataset
- Research questions
- Methodology workflow
- RQ1 to RQ5 results
- Summary findings
- Contributions
- Conclusion

The IEEE-style report summarizes the same workflow and results in a concise academic format.

---

## Final Submission Contents

This repository is intended to support the final project submission and includes:

- Executed notebooks
- Generated PDF figures
- Generated CSV tables
- Final scientific poster
- IEEE-style report
- Workflow diagram
- Dataset link and execution instructions

---

## Author

**Syed Muhammad Huzaifa Ali**  
MSc Software Engineering  
University of Europe for Applied Sciences  
Germany

---

## Acknowledgement

This project was developed for the module:

**AI, Power & Responsibility – Governing Intelligent Systems for Sustainability**

It focuses on responsible AI use in sustainability governance by auditing AI-assisted climate policy analysis.
