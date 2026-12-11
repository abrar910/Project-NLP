# CacheMind: Intelligent NLP Query Intent Classification & Routing System

**Course:** CSE432 — Natural Language Processing  
**Course Instructor:** Samia Nawshin, Assistant Professor, Department of Computer Science & Engineering, Daffodil International University  
**Project Presenters (Project & Results):** Tabassum Tamim Tosmi (ID: 232-15-973), MD. PEAL MIA (ID: 232-15-621), & MD Yahia Sarkar MIM (ID: 232-15-481)  
**Code Reviewers & Code Presenters:** Mirza Abrar Mahir Akif (ID: 232-15-484) & Arnob Sakhor Biswas (ID: 232-15-767)
## Overview
CacheMind classifies user queries into six intent categories (*Abbreviation, Entity, Description, Human, Location,* and *Numeric*) to support query intent routing across model tiers, paired with LIME token-level explainability and an interactive Gradio interface.

## Dataset
- **Name:** `SetFit/TREC-QC` (TREC Question Classification)
- **Source:** https://huggingface.co/datasets/SetFit/TREC-QC
- **Size:** 5,452 training samples across 6 coarse intent classes (7,463 unique preprocessed tokens)

## Models Evaluated (8 Models Across 5 Families)
- **DistilBERT (Transformer):** Accuracy `0.8138`, Precision `0.8204`, Recall `0.8138`, F1 `0.8113`, ROC-AUC `0.9617`
- **Logistic Regression (Linear):** Accuracy `0.7018`, F1 `0.7030`, ROC-AUC `0.9249`
- **Linear SVM (Kernel/Margin):** Accuracy `0.6982`, F1 `0.7004`, ROC-AUC `0.9210`
- **Random Forest (Bagging Ensemble):** Accuracy `0.6890`, F1 `0.6903`, ROC-AUC `0.9053`
- **Multinomial Naive Bayes (Probabilistic):** Accuracy `0.6477`, F1 `0.6457`, ROC-AUC `0.9029`
- **BiLSTM (Deep Learning - RNN):** Accuracy `0.6468`, F1 `0.6425`, ROC-AUC `0.8861`
- **Text-CNN (Deep Learning - CNN):** Accuracy `0.6165`, F1 `0.6195`, ROC-AUC `0.8811`
- **LightGBM (Boosting Ensemble):** Accuracy `0.5651`, F1 `0.5693`, ROC-AUC `0.8351`

## Files in Repository
- `CacheMind_CSE432_NLP_Router.ipynb` — End-to-end Google Colab notebook (EDA, preprocessing, feature engineering, 8 models, hyperparameter tuning, LIME XAI, and Gradio app)
- `README.md` — Project documentation
