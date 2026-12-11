[![Watch the course preview on YouTube](https://img.youtube.com/vi/mj3oN-0mmBo/maxresdefault.jpg)](https://youtu.be/mj3oN-0mmBo)

**Watch the 90-second course preview on YouTube:** https://youtu.be/mj3oN-0mmBo

# AI and ML with Python Mastery: 50 runnable notebooks, from first line of Python to deployed LLM apps

**One structured path from "I have never coded" to "I can build, evaluate, explain, deploy and defend a machine learning system in an interview."**

This repository is the **syllabus and overview** of the full course. It shows exactly what is covered, in what order, and who it is for, so you can decide before you buy anything. A free sample of the material is in [ml-python-learning-notes](https://github.com/yajatraders-AInetizen/ml-python-learning-notes).

| | |
|---|---|
| **50** runnable Jupyter notebooks | **15** modules, beginner to advanced |
| **100** study PDFs (explanation + executed print for every notebook) | **5** portfolio projects with resume bullets |
| **254** interview questions with model answers | **12-week** study plan, cheat sheets, run guide |

No GPU needed. No dataset downloads. Runs on a laptop or free Google Colab.

---

## Who is this for?

| You are... | Start at | What you get from it |
|---|---|---|
| **Complete beginner** (no coding, or only a little) | Module 1 | Python, NumPy, pandas and charts, then the maths you actually need, explained through code |
| **Student or fresher** preparing for AI/ML interviews | Module 3, then Career Pack | Every classic algorithm built and evaluated properly, 254 interview questions, five projects for your resume |
| **Career switcher** (IT, analytics, testing, support, non-tech) | Module 1 or 3, follow the 12-week plan | A guided route with checkpoints so you are not lost in random tutorials |
| **Working analyst or developer** adding ML | Module 4 | Rigorous evaluation, leakage-proof pipelines, forecasting, recommenders, deployment |
| **Practitioner** moving into GenAI | Modules 11 to 13 | LLM fundamentals, RAG with evaluation and security, agents, LoRA, explainability, fairness |

### Who it is not for
- Anyone expecting a certificate, a job guarantee or live mentoring. This is self-paced study material.
- People who want only a quick copy-paste of finished models. Every notebook is built to make you understand and change things.
- Researchers looking for cutting-edge deep learning on large GPUs. The neural-network and LLM material teaches the mechanics at small scale (see "Honest notes").

---

## The learning path

```
BEGINNER                 INTERMEDIATE                      ADVANCED / APPLIED
Module 1 Python   ->     Module 4 Supervised learning ->   Module 8  Time series
Module 2 Maths    ->     Module 5 Unsupervised        ->   Module 9  Recommenders
Module 3 Data prep ->    Module 6 Neural nets + NLP   ->   Module 10 Computer vision
                         Module 7 Capstone            ->   Module 11 Deployment and MLOps
                                                           Module 12 LLMs, RAG, agents, LoRA
                                                           Module 13 Explainability, fairness
                                                           Module 14 Five portfolio projects
                                                           Module 15 SQL and Career Pack
```

---

## Full syllabus

### Level 1: Foundations (Modules 1 to 3)
**Module 1: Python for AI**
- **01 Python essentials for ML:** collections, comprehensions, functions, classes, generators, files and error handling, plus a train/test split written in pure Python
- **02 NumPy:** arrays, vectorisation instead of loops, broadcasting, the view-versus-copy trap
- **03 pandas:** DataFrames, filtering, group-by, merge, pivot, missing values and dates
- **04 Visualisation:** choosing the right chart, multi-panel figures, correlation heatmaps

**Module 2: Maths for ML (taught through code, not proofs)**
- **05 Statistics and probability:** distributions, the Central Limit Theorem, confidence intervals, t-test, Bayes' theorem
- **06 Linear algebra:** vectors, matrices, eigenvalues, SVD, cosine similarity
- **07 Calculus and gradient descent:** derivatives, gradient descent from scratch, learning rates, momentum, stochastic and mini-batch updates

**Module 3: Data preparation (where real projects are won or lost)**
- **08 EDA and cleaning:** duplicates, wrong types, outliers (IQR, z-score), sensible imputation
- **09 Feature engineering:** scaling, encoding, skew transforms, `ColumnTransformer`, measuring what preprocessing really changes
- **10 Splits, cross-validation and data leakage:** stratified and k-fold CV, how leakage happens, how pipelines prevent it, nested validation

### Level 2: Core machine learning (Modules 4 to 7)
**Module 4: Supervised learning**
- **11 Linear regression, Ridge, Lasso:** three ways to fit it, residual checks, overfitting with polynomial features
- **12 Logistic regression:** sigmoid and log-loss, implemented from scratch, thresholds, multi-class softmax
- **13 KNN and Naive Bayes:** built from scratch, effect of k, distance and scaling
- **14 Trees, random forests, boosting:** Gini and entropy, why deep trees overfit, bagging versus boosting, feature and permutation importance
- **15 Support vector machines:** margins, soft margin, RBF kernel, tuning C and gamma
- **16 Evaluation metrics:** confusion matrix, precision, recall, F1, ROC and PR curves, imbalanced classes, threshold tuning, calibration
- **17 Bias, variance and tuning:** learning and validation curves, grid and random search, what to do for high bias versus high variance

**Module 5: Unsupervised learning**
- **18 Clustering:** K-Means from scratch, elbow and silhouette, hierarchical, DBSCAN, customer segmentation
- **19 PCA and dimensionality reduction:** PCA via SVD, choosing components, t-SNE, image reconstruction
- **20 Anomaly detection:** z-score and IQR, Isolation Forest, LOF, One-Class SVM, evaluating with few known anomalies

**Module 6: Neural networks and the road to GenAI**
- **21 Neural network from scratch in NumPy:** backpropagation derived and implemented, numerical gradient checking
- **22 MLPs in practice:** loss curves, architectures, regularisation, early stopping
- **23 NLP:** tokenising, bag-of-words, TF-IDF, n-grams, a text classifier you can inspect
- **24 Embeddings, attention, transformers:** scaled dot-product attention from scratch, positional encoding, causal masks, multi-head attention, temperature, top-k and top-p sampling
- **25 RAG from scratch:** chunking, TF-IDF and BM25 retrieval, recall@k and MRR, grounded prompts

**Module 7: Capstone**
- **26 Customer churn, end to end:** business framing, baseline, leak-proof pipeline, model comparison with CV, threshold chosen from business cost, explanation, saving, reloading and serving

### Level 3: Specialisations and applied skills (Modules 8 to 13)
**Module 8: Time series and forecasting**
- **27** trend, seasonality, decomposition, stationarity, ACF
- **28** exponential smoothing (simple, Holt, Holt-Winters), autoregression, MAE/RMSE/MAPE/MASE, prediction intervals
- **29** lag and rolling features without leaking the future, gradient boosting forecasts, walk-forward backtesting, multi-step forecasting

**Module 9: Recommender systems**
- **30** popularity baselines, cold start, content-based with TF-IDF and cosine similarity
- **31** user-based and item-based collaborative filtering, matrix factorisation from scratch with biases and regularisation
- **32** precision@k, recall@k, MAP, NDCG, coverage, diversity, novelty, hybrid recommenders, re-ranking

**Module 10: Computer vision**
- **33** images as arrays, convolution from scratch, blur, sharpen and edge filters, histograms and thresholding
- **34** HOG-style features, fair feature comparison, robustness to shifts and noise, data augmentation
- **35** a CNN with forward and backward passes written in NumPy, gradient checks, comparison with a dense network, visualising learned filters

**Module 11: Deployment and MLOps**
- **36** notebook to production: one pipeline object, model versioning, input schema validation, behavioural tests
- **37** serving as an API, latency and throughput, batch versus real-time, FastAPI / Streamlit / Docker templates, safe rollout
- **38** data, concept and label drift, PSI and KS tests, performance decay alarms, retraining decisions, experiment tracking

**Module 12: LLMs and GenAI applications**
- **39** tokens and BPE from scratch, prompt design, validated JSON output with retries, cost and context-window estimates
- **40** a complete RAG app: ingestion, chunking, metadata filters, hybrid retrieval, citations, evaluation set, prompt-injection and data-leak defences
- **41** agent loops, tool schemas, step limits, allow-lists, confirmation steps, and when not to use an agent
- **42** prompting versus RAG versus fine-tuning, LoRA explained with working math and implemented in NumPy, instruction and preference tuning, LLM evaluation plans

**Module 13: Explainability and responsible AI**
- **43** coefficients versus permutation importance, partial dependence and ICE, exact Shapley values from first principles, local surrogates, counterfactuals
- **44** group fairness metrics, proxy variables, mitigation trade-offs, k-anonymity, differential privacy basics, model cards and a responsible-AI checklist

### Level 4: Portfolio and career (Modules 14 and 15)
**Module 14: Five portfolio projects** (each has a project README and a PDF with resume bullets and an interview story)
- **45 Credit card fraud detection:** extreme imbalance, velocity features without leakage, time-based split, precision-recall, threshold chosen from money
- **46 House price prediction with uncertainty:** log targets, fair model comparison, calibrated prediction intervals, residuals by segment
- **47 Customer review sentiment:** text pipeline, negation and n-grams, Naive Bayes vs logistic regression vs SVM, error analysis, business themes
- **48 Retail demand forecasting and inventory:** one global model for many series, rolling-origin backtest, safety stock, value of a better forecast
- **49 Movie recommender service:** a hybrid recommender packaged as a class with save/load, cold start for users and items, explanations, automated tests

**Module 15: Career Pack**
- **50 SQL for data science:** joins, CTEs, window functions, cohorts, retention, funnels, A/B summaries, query plans
- **Interview question bank:** 254 questions with model answers across 19 topics
- **Cheat sheets:** Python, NumPy, pandas, statistics, algorithm chooser, metrics, deep learning, SQL, LLM/RAG, deployment checklist
- **12-week study plan:** weekly schedule, checkpoints, interview preparation, resume checklist

---

## How every notebook is built
- **Explains the "why" first**, then the code, with comments on every important line
- **Saved outputs and charts**, so you can read before you run anything
- **Key takeaways, "try it yourself" exercises and the interview questions** the topic prepares you for
- **Three files per topic, each in its own folder:** the runnable `.ipynb`, an *Explanation* PDF (concepts, reasoning, results, no code) and an *Executed* PDF (the notebook exactly as it ran, input and output)
- **Learn by rebuilding:** neural networks, CNNs, attention, SHAP, LoRA, K-Means, matrix factorisation and more are written from scratch so you see what the libraries hide

## What you can do after finishing
- Build a leak-proof ML pipeline and choose metrics and thresholds from business cost, not habit
- Forecast demand and recommend products, and prove your method beats a strong baseline
- Explain any model to a non-technical stakeholder, and test it for fairness
- Package a model, serve it, monitor drift and decide when to retrain
- Build a RAG app with citations, an evaluation set and basic security, and explain agents and LoRA clearly
- Walk an interviewer through five end-to-end projects, and answer 254 common questions

## Honest notes (read these before buying)
- Datasets are scikit-learn built-ins or **synthetic data generated inside the notebooks**, so everything runs offline. Synthetic data teaches the method; repeat the portfolio projects on a public real dataset before putting results on a resume.
- Neural networks, CNNs, attention and LoRA are implemented in **NumPy for understanding**. This is not a PyTorch/TensorFlow production course.
- The LLM, RAG and agent notebooks use a clearly labelled **mock LLM**, so there are no API keys or live calls. Real-API code is shown for reference.
- The FastAPI, Streamlit and Docker files in Module 11 are **provided templates that I have not run end to end**, and they are labelled that way.
- The Explanation PDFs mirror the notebooks. They are study guides, not a replacement for a textbook.

## Try before you decide
Free sample notebooks, cheat sheets and 41 interview questions: [ml-python-learning-notes](https://github.com/yajatraders-AInetizen/ml-python-learning-notes)

## Get the course or ask a question
Topmate: https://topmate.io/yaja_digital

Not sure where to start? Tell me your background and goal and I will point you to the right module.

*By Yaja Digital, AI/ML educator.*
