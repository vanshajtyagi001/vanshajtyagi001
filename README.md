<h1 align="center">Vanshaj Tyagi</h1>

<p align="center">
  <i>ML systems that explain themselves: GNNs from scratch, grounded LLMs, fraud triage that never auto-blocks.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/B.Tech_CSE-JIIT_Noida_2027-1f6feb?style=flat" />
  <img src="https://img.shields.io/badge/Presented-3rd_Global_AI_Summit_2026-8957e5?style=flat" />
  <img src="https://img.shields.io/badge/Open_to-ML_and_SWE_roles-2ea043?style=flat" />
</p>

---

## About

```python
class Vanshaj:
    studying    = "B.Tech CSE at JIIT Noida (2023 - 2027)"
    builds      = ["GNNs written from scratch",
                   "Graph-RAG and federated GraphRAG for clinical data",
                   "fraud triage with a human in the loop",
                   "end-to-end computer vision apps"]
    habit       = "read the failures, not just the score"
    languages   = ["Python", "C++", "JavaScript", "SQL"]
    looking_for = "ML engineering and software roles, graduating 2027"
```

---

## Selected Work

### [Clinical Aegis](https://github.com/vanshajtyagi001/Clinical_Aegis)
Privacy-preserving federated GraphRAG that catches drug-disease contraindications across hospital silos without centralizing patient records.

- **How it works:** BioBERT entity extraction, a Neo4j graph per silo, GraphSAGE trained locally with differential privacy, FedAvg aggregation, and Groq-backed report synthesis. Five simulated hospital silos built from MIMIC-IV-Ext-DiReCT and eICU data (999 patients).
- **Result:** on 50 multi-morbid cases (160 cross-silo contraindications), **100% recall (160/160) at 96.8% precision**, against 41.2% recall for an un-grounded LLM.
- **Stack:** Python, PyTorch Geometric, Neo4j, BioBERT, FastAPI, Streamlit.

### [Diagnostic Odyssey](https://github.com/vanshajtyagi001/Diagnostic-Odyssey-MIMIC)
Graph-RAG over clinical notes: entities go into a Neo4j graph, and Llama-3.3-70B reports are grounded with live PubMed retrieval.

- **How it works:** 2.64M MIMIC-IV notes processed into 1.1M entities, served through a FastAPI backend. Built in a team of three.
- **Result:** **grounding score 0.46 vs 0.28** for an unconstrained LLM baseline, across 4 prompting frameworks and 10 unseen cases.
- **Stack:** Python, FastAPI, Neo4j, BioBERT, Llama-3.3-70B.

### [LENS](https://github.com/vanshajtyagi001/LENS-project)
A graph neural network, written from scratch in PyTorch, that classifies language-experience groups from fMRI connectivity.

- **How it works:** contrastive pre-training, then encoder fine-tuning on connectivity matrices and demographics.
- **Result:** **77.22% accuracy** in 10-fold cross-validation on 92 subjects. Presented at the 3rd Global AI Summit 2026, Bennett University.
- **Stack:** Python, PyTorch, Nilearn.

### [FraudSentinel](https://github.com/vanshajtyagi001/FraudSentinel)
Three-tier payment-fraud triage (FLAG, ESCALATE, PASS) that never blocks a transaction automatically.

- **How it works:** class-weighted LightGBM, thresholds tuned with cost-weighted precision-recall analysis, SHAP explanations for audit trails.
- **Result:** **88.7% of fraud captured** on a 118K-transaction held-out set; PR-AUC 0.3172, 9x the random baseline.
- **Stack:** Python, LightGBM, SHAP, Pandas, scikit-learn.

### [Smart Waste Segregation](https://github.com/vanshajtyagi001/SmartWasteSegregation)
Full-stack app that classifies waste from a live webcam, built during my JIIT HPC and deep learning internship.

- **How it works:** a custom 3-layer PyTorch CNN trained on a 2,000-image TrashNet subset, served through a Node/Express backend and a React frontend, with scan analytics stored in MongoDB.
- **Result:** train-validation gap cut from **26% to 9%**; image preprocessing sped up 18.5x with OpenMP across 96 CPU threads.
- **Stack:** PyTorch, React, Node.js, Express, MongoDB, OpenMP, CUDA.

---

## How I Check My Own Work

<details>
<summary>Open for the failure cases and limits behind the numbers</summary>

<br>

- **Clinical Aegis.** I compared the federated system against an un-grounded LLM and against a single-silo GraphRAG. The single-silo version caught 0% of the cross-silo contraindications, which is the case for the federated design. The benchmark is 50 cases against a 20-rule ontology, so I read the results as proof that the pipeline works end to end, not as a claim about clinical safety.
- **Diagnostic Odyssey.** The rubric score (4.5/5 vs 2.1/5) was assigned by our three-person team, not clinicians, so I treat it as a sanity check next to the automated metrics. Reading raw outputs exposed a failure the averages hid: BioBERT's subword tokens split words like "cirrhosis" into broken graph nodes, and the model then dropped real comorbidities. Retrieval depth mattered too: grounding fell from 0.46 at Top-K = 3 to 0.35 at K = 10.
- **LENS.** A 12-sample test split was too noisy to trust, so I moved to 10-fold cross-validation.
- **Smart Waste Segregation.** The first CNN overfit and ignored the smaller classes. Class-weighted loss, augmentation and weight decay closed the gap.
- **Next on my list.** Clean the BioBERT subword fragments out of the Diagnostic Odyssey graph, and replace token-overlap scoring with an entailment model.

</details>

---

## Tools

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />
</p>

Also: LightGBM, SHAP, Pandas, NumPy, BioBERT, Llama-3.3-70B (Groq API), CUDA, OpenMP.

---

## Highlights

- Finalist (Top 3), team CodeWiz, coding competition by Knuth Programming Hub, JIIT Noida (Nov 2024)
- Co-authored LENS, presented at the 3rd Global AI Summit 2026, Bennett University
- 1000+ DSA problems solved in C++ and Python across LeetCode, GeeksforGeeks and Codeforces

---

## Contact

If you are building something where models have to be trustworthy, I would like to hear about it.

[LinkedIn](https://linkedin.com/in/vanshajtyagi001) | vanshaj.533@gmail.com
