<!-- Profile README for akphp7 (repository akphp7/akphp7). -->

<div align="center">

# Hi, I'm Alok Kumar 👋

### M.Tech CSE @ NIT Rourkela · Machine Learning · Time-Series & Applied AI · Backend Systems

I build **ML systems that are evaluated honestly**: leak-free splits, multiple seeds, bootstrap confidence intervals, and clear statements of what a model *can't* do.

<p>
  <a href="https://www.linkedin.com/in/alok221b/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:aloknitrkl25@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

</div>

---

## 👨‍💻 About Me

- 🎓 **M.Tech, Computer Science & Engineering — NIT Rourkela** (2025–present, CGPA 8.30)
- 🏅 **GATE 2024 & 2025 qualified:** AIR 2678 of 170,825 candidates (score 622, 2025).
- 🔬 Research in the **Wireless Networks & Computing Lab** with Prof. Manmath N. Sahoo: multi-task forecasting for power grids (GateXer).
- 🤖 **ML focus:** time-series forecasting, contrastive / representation learning, explainable AI, tabular ML with leakage control.
- 🧠 **GenAI focus:** RAG, hybrid retrieval, embeddings, LLM-as-judge, agentic workflows (PydanticAI).
- ⚙️ **Engineering focus:** FastAPI services, full-stack apps, and systems programming in C / C++.
- 🎯 **Open to:** Software Engineer / ML Engineer / Data Scientist roles.

---

## 💼 Experience

| Role | Organisation | Period |
|---|---|---|
| Data Analyst Intern | NBPDCL (North Bihar Power Distribution Company), Patna | Mar 2023 – Jul 2023 |

- Wrote and optimised SQL queries and scripts to extract and analyse operational data, producing reports used for business intelligence and operational decisions.
- Supported database maintenance and performance tuning across backup, recovery, security and data-quality workflows.

---

## 🚀 Featured Projects

### 🔬 Research & Machine Learning

#### [GateXer — Routed Cross-Attention for Multi-Task Energy Forecasting](https://github.com/akphp7/GateXer)
Forecasts next-24h **electricity load, solar and wind** jointly; a router with zero-initialised gates learns *where* cross-source sharing actually helps.
- **Lowest error on all 11 power grids** (4 U.S. operators, 7 European countries) vs. PatchTST, iTransformer, TimeXer, DLinear.
- **4.8% lower nMAE on average** than the strongest baseline; 95% bootstrap intervals above zero on every grid.
- **550+ runs, 3 seeds**; ablations show gains come from both cross-source and weather sharing (solar **8.6%**, load **6.2%**).
- Only **633k parameters**, ~100 s per training run. Manuscript in preparation.

**Tech:** Python, PyTorch, Transformers, time-series forecasting

#### [Latent Lens — Camera-Robust Contrastive Embeddings for Rare Retinal Diseases](https://github.com/akphp7/Latent-Lens-Camera-Robust-Contrastive-Embeddings-for-Rare-Retinal-Diseases)
ZEISS India BeyondCode'26 hackathon (solo). DINOv2-small fine-tuned with contrastive learning + camera-style randomisation.
- Rare-disease macro AUROC **0.894 vs 0.837** over the frozen model; unseen-camera AUROC recovered from 0.742 → **0.825**.
- Calibrated trust layer (ECE 0.024) with retrieval-backed explanations.

**Tech:** PyTorch, DINOv2, SimCLR / SupCon, timm

#### [DeliverIQ — Leakage-Aware Food Delivery ETA Prediction & Serving](https://github.com/akphp7/DeliverIQ-Leakage-Aware-Food-Delivery-ETA-Prediction-Serving-System)
Predicts delivery time at order placement with a calibrated 80% range and top-3 SHAP reasons, served via FastAPI.
- **3.13 min MAE**, R² 0.832; 80% interval covers **80.5%** of orders; R² 0.844 vs 0.76 published on the same benchmark.
- ~65 ms per prediction, rule-based fallback, 33 pytest tests in CI.

**Tech:** XGBoost, SHAP, FastAPI, SQL, pytest, GitHub Actions

#### [Direct Spatiotemporal AQI Classifier (AirDelhi)](https://github.com/akphp7/aqi-classification-airdelhi)
Trains directly on 6-class AQI instead of regress-then-bin; exposes **94% location / 99% timestamp leakage** in the official split.
- Direct classifiers (RF, XGBoost, LightGBM, MLP) beat regress-then-threshold by **+6.8 to 18.4 pp Macro-F1**, every gap significant under paired bootstrap (95% CI).
- SHAP on LightGBM identifies hour-of-day and humidity as the top AQI predictors.

**Tech:** scikit-learn, XGBoost, LightGBM, SHAP, spatial / temporal CV

#### [Explainable Multimodal Urban Traffic Profiling](https://github.com/akphp7/mtp-explainability)
Post-hoc explainability for MTP (AAAI 2026): exact Shapley modality attribution + SHAP / Grad-CAM / LIME within modalities. *(M.Tech thesis, in progress.)*

### 🤖 Applied AI & Backend

#### [DocIntelAI — Cited Q&A over SEC Filings](https://github.com/akphp7/DocIntelAI)
Ask plain-English questions about 25 SEC 10-K filings and get answers with **inline citations** to the exact passage; a fail-closed LLM-as-judge blocks unverified answers.
- Cut retrieval latency by **92% (14.0 s → 1.1 s)** by fixing connection-pool exhaustion in the hybrid retrieval engine.
- 100% answer rate on a 10-query benchmark; both services containerised with Docker.

**Tech:** FastAPI, PydanticAI, Gemini, Supabase pgvector, hybrid retrieval (vector + FTS + RRF), React + TypeScript

#### [VulnTracker — Risk-Based Vulnerability Prioritisation](https://github.com/akphp7/vuln-priority-tracker)
Ranks container-scan findings by real-world risk using **CISA KEV + EPSS**, assigns owners/deadlines, and closes findings only when a later scan proves the fix.
**Tech:** Python, SQLite, Streamlit, Trivy

### 🌐 Full-Stack & Systems

- **[BookOps](https://github.com/akphp7/BookOps)** — multi-tenant booking & payments SaaS: public booking pages, OTP verification, Stripe 90/10 split payouts, Google Calendar sync. *(React, Node.js, MongoDB, Stripe)*
- **[Multithreaded HTTP Proxy with LRU Cache](https://github.com/akphp7/Multithreaded-Proxy-Web-server-)** — C / POSIX threads; 300+ concurrent clients, **506× latency reduction** on cache hits, 430+ req/s.
- **[Timetable System](https://github.com/akphp7/Timetable-System)** — conflict-free college timetable generator with role-based access and Excel export. *(Flask, SQLite)*

---

## 🧰 Tech Stack

**Languages**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL">
</p>

**Machine Learning & AI**

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square" alt="XGBoost">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face">
  <img src="https://img.shields.io/badge/SHAP-8A2BE2?style=flat-square" alt="SHAP">
  <img src="https://img.shields.io/badge/RAG_/_pgvector-3FCF8E?style=flat-square" alt="RAG / pgvector">
</p>

**Backend, Web & Data**

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
</p>

**Tools**

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle">
</p>

---

## 🔬 Research Interests

| Area | Interests |
|---|---|
| Time-series forecasting | Multi-task forecasting, negative transfer, energy & air-quality data |
| Representation learning | Contrastive learning, domain shift, few-shot / rare classes |
| Explainable AI | Shapley attribution, multimodal explanations, calibration |
| Trustworthy evaluation | Data-leakage detection, leak-free CV, bootstrap significance |

## 🌱 Currently

- 📝 Preparing the GateXer manuscript.
- 🧩 Building the explainability layer for multimodal traffic profiling (M.Tech thesis).
- 💼 Preparing for placements: DSA, system design, and ML interviews.

---

## 🎓 Education

**Master of Technology, Computer Science & Engineering** — CGPA 8.30  
National Institute of Technology Rourkela · Aug 2025 – present

**Bachelor of Technology, Computer Science & Engineering** — CGPA 8.77  
Bakhtiyarpur College of Engineering, Patna · 2020 – 2024

**Relevant coursework:** Data Structures & Algorithms · Machine Learning · Deep Learning · Object-Oriented Programming · Operating Systems · Advanced Computer Networks

---

## 🏅 Achievements

- **GATE CSE qualified in 2024 and 2025:** All India Rank 2678 of 170,825 candidates, GATE score 622 (2025).
- **ZEISS India BeyondCode'26:** solo submission, *Latent Lens* (contrastive learning for rare retinal diseases).

---

<div align="center">
<sub>Thanks for visiting! ⭐ a repo if you find it useful.</sub>
</div>
