Hello, I'm Selim Esad Alkan
About Me

I'm a final-year Computer Science student at Dokuz Eylül University focused on Data Science and Machine Learning. I like building end-to-end ML systems: from SQL and feature engineering to tracked experiments and a served model, and I try to back every design decision with data.

Current focus: Customer analytics, NLP with transformers, and shipping models behind clean APIs
Looking for: Junior Data Scientist / ML Engineer roles

LinkedIn · Kaggle · LeetCode · Google Scholar

Technical Toolbox
Category	Tools & Technologies
Languages	Python, SQL, C, C#
Data	PostgreSQL, Pandas, NumPy
AI & ML	Scikit-learn, XGBoost, PyTorch, Hugging Face Transformers
NLP	Word2Vec (Gensim), VADER, NLTK, RoBERTa fine-tuning
MLOps & Serving	MLflow (tracking + model registry), FastAPI, Docker, pytest
Analysis & Viz	Matplotlib, Seaborn
Featured Projects
Churn Prediction System (SQL to API)

End-to-end churn pipeline on the UCI Online Retail II dataset (~1M raw transactions).

SQL-first pipeline in PostgreSQL: raw -> clean -> features, with every cleaning rule and its row impact documented
Churn definition chosen with data: snapshot date and 120-day window validated across two years; filtering to active customers brought the churn rate from ~58% down to ~35%
Leakage-safe features: features come strictly before the snapshot, labels strictly after, with an explicit SQL check
Dummy baseline vs. Logistic Regression vs. Random Forest, compared with stratified 5-fold CV on ROC-AUC
MLflow experiment tracking and model registry; served through a validated FastAPI endpoint; containerized with Docker; tested with pytest
Yelp Sentiment Analysis: RoBERTa Fine-Tuning

Transformer counterpart to the Word2Vec pipeline, evaluated on the same data and same split.

Fine-tuned roberta-base with class-weighted loss
Accuracy 0.90 / Macro F1 0.78; Neutral remains the hardest class (F1 0.58)
Shows why static embeddings struggle with negation ("not good") and how a contextual model fixes it
Yelp Sentiment Analysis: Word2Vec Pipeline

Classical NLP baseline for 3-class sentiment (negative / neutral / positive).

Hybrid features: TF-IDF weighted Word2Vec + VADER scores
SMOTE inside an imblearn pipeline to avoid data leakage, tuned with RandomizedSearchCV
Four feature configs x four classifiers benchmarked; served via FastAPI with a web UI
Customer Segmentation & CLV Analysis (RFM)

Customer behavior analysis on the UCI Online Retail II dataset.

RFM metrics with rule-based segments and an approximate 12-month CLV
K-Means clustering on log-scaled RFM features, with k chosen via elbow and silhouette
What I care about
Fair comparisons: same data, same split, honest metrics
Decisions backed by data, documented where the code lives
Reproducible code: modular src/, pinned requirements, tests
Being upfront about limitations, not just best-case numbers
