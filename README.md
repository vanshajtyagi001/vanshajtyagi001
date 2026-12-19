<h1 align="center">Hi, I'm Vanshaj 👋</h1>

<p align="center">
  <i>ML systems that explain themselves: GNNs from scratch, grounded LLMs, fraud triage that never auto-blocks.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/B.Tech_CSE-JIIT_Noida_'27-1f6feb?style=flat" />
  <img src="https://img.shields.io/badge/Presented-3rd_Global_AI_Summit_2026-8957e5?style=flat" />
  <img src="https://img.shields.io/badge/Open_to-ML_%26_SWE_roles_2027-2ea043?style=flat" />
</p>

---

```python
class Vanshaj:
    studying   = "B.Tech CSE @ JIIT Noida (2023 - 2027)"
    builds     = ["GNNs written from scratch", "Graph-RAG over clinical notes", "fraud triage with a human in the loop", "a webcam waste classifier, end to end"]
    habit      = "read the failures, not just the score"
    languages  = ["Python", "C++", "JavaScript", "SQL"]
    published  = "Co-authored LENS, presented at the 3rd Global AI Summit 2026 (Bennett University)"
    solved     = "1000+ DSA problems"
    looking_for = "ML engineering / software roles and internships"
```

## 🔭 What I've built

| Project | What it does | Numbers worth knowing |
|---|---|---|
| 🩺 [**Diagnostic Odyssey**](https://github.com/vanshajtyagi001/Diagnostic-Odyssey-MIMIC) | Graph-RAG over clinical notes: extracts entities into a Neo4j graph and grounds Llama-3.3-70B reports with live PubMed retrieval, behind a FastAPI backend | 2.64M MIMIC-IV notes → 1.1M entities; grounding score 0.46 vs 0.28 for an unconstrained LLM baseline |
| 🛡️ [**FraudSentinel**](https://github.com/vanshajtyagi001/FraudSentinel) | Three-tier payment-fraud triage (FLAG / ESCALATE / PASS) with a class-weighted LightGBM model, cost-weighted thresholds and SHAP explanations | 88.7% of fraud captured on a 118K-transaction held-out set; PR-AUC 0.3172 (9x the random baseline); never auto-blocks |
| 🧠 [**LENS**](https://github.com/vanshajtyagi001/LENS-project) | Graph neural network, written from scratch in PyTorch, that classifies language-experience groups from fMRI connectivity, with contrastive pre-training and fine-tuning | 77.22% accuracy in 10-fold cross-validation on 92 subjects; presented at the 3rd Global AI Summit 2026 |
| ♻️ [**Smart Waste Segregation**](https://github.com/vanshajtyagi001/SmartWasteSegregation) | Full-stack app that classifies waste from a live webcam: a custom 3-layer PyTorch CNN trained on a 2,000-image TrashNet subset, served through a Node/Express backend and a React frontend, with scan analytics stored in MongoDB | Train-validation gap cut from 26% to 9%; image preprocessing sped up 18.5x with OpenMP across 96 CPU threads on a supercomputer |

<details>
<summary><b>🔍 How I evaluate my own work (click to open)</b></summary>

<br>

- **Diagnostic Odyssey.** I compared grounded reports against an unconstrained LLM across 4 prompting frameworks and 10 unseen MTSamples cases. The rubric (4.5/5 vs 2.1/5) was scored by our 3-person team, not clinicians, so I treat it as a sanity check next to the automated metrics. Reading the raw outputs showed a failure the averages hid: BioBERT's subword tokens split words like "cirrhosis" into broken graph nodes, and the model then dropped real comorbidities.
- **Retrieval and temperature.** Sweeping retrieval depth showed that more context hurt: grounding fell from 0.46 at Top-K = 3 to 0.35 at K = 10.
- **Smart Waste Segregation.** The first CNN overfit and ignored the smaller classes. Class-weighted loss, augmentation and weight decay closed the train-validation gap from 26% to 9%.
- **LENS.** A 12-sample test split was too noisy to trust, so I moved to 10-fold cross-validation.
- **Next on my list.** Clean up the BioBERT subword fragments in the graph, and replace token-overlap scoring with an entailment model.

</details>

## 🧰 Tools I reach for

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

## 🏆 Along the way

- 🥉 **Finalist (Top 3)**, team CodeWiz, coding competition by Knuth Programming Hub, JIIT Noida (Nov 2024)
- 📝 **Co-authored LENS**, presented at the 3rd Global AI Summit 2026, Bennett University
- 🧩 **1000+ DSA problems** solved in C++ and Python across LeetCode, GeeksforGeeks and Codeforces

## 📊 GitHub stats

<p align="center">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=vanshajtyagi001&show_icons=true&theme=tokyonight&hide_border=true" />
</p>

## 📫 Let's talk

If you're building something where models have to be trustworthy, I'd like to hear about it.

- 💼 [LinkedIn](https://linkedin.com/in/vanshajtyagi001)
- ✉️ vanshaj.533@gmail.com

<p align="center"><sub>Built with curiosity, edited after reading the failure cases.</sub></p>
