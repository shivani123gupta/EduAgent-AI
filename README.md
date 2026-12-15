# EduAgent AI

![Status](https://img.shields.io/badge/status-in_development-orange) ![Python](https://img.shields.io/badge/Python-3.x-blue) ![Platform](https://img.shields.io/badge/platform-Kaggle-20BEFF)

**A verification-driven, explainable multi-agent AI framework for higher education.**

EduAgent AI is an ongoing research and development project combining early academic risk prediction, retrieval-augmented generation (RAG), personalized tutoring and intelligent assessment.

![Proposed architecture](architecture/overview.svg)

## Research objectives
- Predict academic outcomes using information available by day 60.
- Generate source-grounded academic answers and assessments.
- Evaluate multi-agent verification against single-agent baselines.
- Explain predictions and assess reliability and fairness.

## Getting started
Use [Kaggle Notebooks](https://www.kaggle.com/code/new). Download the [OULAD dataset](https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset), extract and attach its CSV files. Import the starter notebook from [notebooks](notebooks/). Keep student-level data and credentials out of Git.

## Proposed stack
Python, pandas, scikit-learn, XGBoost, LightGBM, CatBoost, SHAP, LangGraph, Gemini, ChromaDB and Streamlit.

## Evaluation
Compare grouped student-level splits and a later-cohort holdout where feasible. Report accuracy, macro F1, balanced accuracy, ROC-AUC and calibration. For question answering compare LLM-only, RAG, multi-agent and verified multi-agent baselines using answer correctness, citation support, retrieval recall and latency.

No experimental accuracy or completed agent functionality is claimed yet.

## Repository
- [notebooks](notebooks/) — Kaggle experiments
- [architecture](architecture/) — proposed system design
- [research](research/) — methodology and evaluation protocol
- [Roadmap](ROADMAP.md) — milestones
- [requirements.txt](requirements.txt) — initial dependencies

## Author
Shivani Gupta — Assistant Professor and Research Scholar

[LinkedIn](https://www.linkedin.com/in/shivanigupta668)

## Status
Research prototype in development. Dataset rights remain with their respective owners. No project license has been selected yet.
