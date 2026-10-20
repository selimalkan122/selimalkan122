# Hello, I'm Selim Esad Alkan 👋

Final-year **Computer Science** student at **Dokuz Eylül University**, focused on **Data Science** and **Machine Learning**.
I like building end-to-end ML systems, from SQL and feature engineering to tracked experiments and a served model, and I try to back every design decision with data.

- 🔭 **Current focus:** Customer analytics, NLP with transformers, and shipping models behind clean APIs
- 🎯 **Looking for:** Junior Data Scientist / ML Engineer roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-selim--esad--alkan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/selim-esad-alkan)
[![Kaggle](https://img.shields.io/badge/Kaggle-selimalkan12-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/selimalkan12)
[![LeetCode](https://img.shields.io/badge/LeetCode-SelimAlkan-FFA116?logo=leetcode&logoColor=white)](https://leetcode.com/u/SelimAlkan/)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-profile-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=hK1c_mwAAAAJ&hl=tr)

---

## 🛠️ Technical Toolbox

| Category            | Tools & Technologies                                        |
|:--------------------|:------------------------------------------------------------|
| **Languages**       | Python, SQL, C, C#                                          |
| **Data**            | PostgreSQL, Pandas, NumPy                                   |
| **AI & ML**         | Scikit-learn, XGBoost, PyTorch, Hugging Face Transformers   |
| **NLP**             | Word2Vec (Gensim), VADER, NLTK, RoBERTa fine-tuning         |
| **MLOps & Serving** | MLflow (tracking + registry), FastAPI, Docker, pytest       |
| **Analysis & Viz**  | Matplotlib, Seaborn                                         |

---

## 🚀 Featured Projects

### [Churn Prediction System (SQL to API)](https://github.com/selimalkan122/churn-prediction-system)

End-to-end churn pipeline on the UCI Online Retail II dataset (~1M raw transactions).

- **SQL-first pipeline** in PostgreSQL (`raw → clean → features`) with every cleaning rule and its row impact documented
- **Churn definition chosen with data:** snapshot date and 120-day window validated across two years; filtering to active customers brought the churn rate from ~58% down to ~35%
- **Leakage-safe features:** features strictly before the snapshot, labels strictly after, with an explicit SQL check
- Dummy baseline vs. Logistic Regression vs. Random Forest, compared with stratified 5-fold CV on ROC-AUC
- **MLflow** tracking and model registry, **FastAPI** endpoint with input validation, **Docker**, **pytest**

### [Yelp Sentiment Analysis: RoBERTa Fine-Tuning](https://github.com/selimalkan122/Sentiment_Analysis_Project-RoBERTa_Based)

Transformer counterpart to the Word2Vec pipeline, evaluated on the **same data and same split**.

- Fine-tuned `roberta-base` with class-weighted loss
- **Accuracy 0.90 / Macro F1 0.78**; Neutral remains the hardest class (F1 0.58)
- Shows why static embeddings struggle with negation ("not good") and how a contextual model fixes it

### [Yelp Sentiment Analysis: Word2Vec Pipeline](https://github.com/selimalkan122/Sentiment_Analysis_Project-Word2Vec_Based)

Classical NLP baseline for 3-class sentiment (negative / neutral / positive).

- Hybrid features: TF-IDF weighted Word2Vec + VADER scores
- SMOTE inside an `imblearn` pipeline to avoid data leakage, tuned with RandomizedSearchCV
- 4 feature configurations × 4 classifiers benchmarked; served via FastAPI with a web UI

### [Customer Segmentation & CLV Analysis (RFM)](https://github.com/selimalkan122/rfm-project)

Customer behavior analysis on the UCI Online Retail II dataset.

- RFM metrics with rule-based segments and an approximate 12-month CLV
- K-Means clustering on log-scaled RFM features, with k chosen via elbow and silhouette

---

##  What I care about

- Fair comparisons: same data, same split, honest metrics
- Decisions backed by data and documented where the code lives
- Reproducible code: modular `src/`, pinned requirements, tests
- Being upfront about limitations, not just best-case numbers
