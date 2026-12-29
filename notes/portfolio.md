# Portfolio Log

## Phase 0: Setup ✅ (25 July 2026)
- Repo created, apps installed, GitHub set up.

## Phase 1: Python Fundamentals ✅ (25 July 2026 to October 2026)
- **Resources used:** A Byte of Python, a free YouTube Python course, Harvard's CS50P
- **Key things learned:** variables, conditionals, loops, data structures, functions, exceptions, libraries, unit tests with pytest, file I/O and CSV, regular expressions, object-oriented programming
- **Mini-projects done:** number guessing game, random password generator, Personal Expense Tracker (CS50P final project)
- **Code:** [CS50P-Codes](https://github.com/casualmahir/CS50P-Codes) and [Learning-Python-From-YouTube](https://github.com/casualmahir/Learning-Python-From-YouTube)

## Phase 2: AI Foundations ✅ (October 2026 to 3 December 2026)
- **Resources used:** Harvard's CS50AI (CS50's Introduction to Artificial Intelligence with Python)
- **Key things learned:** search algorithms, knowledge and logic, probability and uncertainty, optimization, machine learning basics, neural networks, language processing
- **Projects done:** twelve course projects, including Tic-Tac-Toe, Minesweeper, PageRank, Heredity, Crossword, Shopping, Traffic and a language parser (code not published, per CS50's academic honesty policy)
- **Certificate:** [CS50AI Certificate](https://cs50.harvard.edu/certificates/22b0fd5d-af08-4b46-8fa5-c9a584e94d8e)

## Phase 3: Data Science ✅ (5 December 2026 to 15 December 2026)
- **Resources used:** NumPy "absolute basics for beginners", Kaggle Learn: Pandas, Data Cleaning and Data Visualization
- **Key things learned:** NumPy arrays, indexing, broadcasting, DataFrames and Series, `loc` and `iloc`, `groupby`, merging tables, handling missing values, scaling and normalization, parsing dates, character encodings, cleaning inconsistent text, and charts with seaborn (line, bar, heatmap, scatter, histogram, KDE)
- **Code:** [Kaggle-Data-Science-Practice](https://github.com/casualmahir/Kaggle-Data-Science-Practice)
- **Next:** my first data project (Phase 4)

## Phase 4: First Data Project ✅ (17 December 2026 to 18 December 2026)
- **Project:** How did retail prices of rice, lentils, palm oil and wheat flour change in Bangladesh between 2010 and 2023, and which was the most volatile?
- **Resources used:** WFP Bangladesh food prices dataset on Kaggle (CC0), pandas, seaborn, Kaggle notebooks
- **Key things learned:** reading a messy real dataset (an extra row of codes that turned every column into text), finding and handling data errors, noticing that the data changes completely in July 2020 and analysing the two periods separately, fixed market panels per commodity, sensitivity testing, measuring volatility, and writing honest limitations
- **Main result:** after mid-2020 wheat flour, lentils and palm oil rose sharply while rice stayed steady, and palm oil became the most volatile
- **Code:** [Bangladesh-Food-Prices-Analysis](https://github.com/casualmahir/Bangladesh-Food-Prices-Analysis)
- **Next:** Kaggle Intro to Machine Learning (Phase 5)

## Phase 5: Intro to Machine Learning ✅ (18 December 2026 to 19 December 2026)
- **Resources used:** Kaggle Learn: Intro to Machine Learning, scikit-learn, pandas
- **Key things learned:** choosing a target and features, decision trees, splitting data into training and validation sets, mean absolute error, underfitting and overfitting, tuning tree size, random forests, and submitting predictions to a Kaggle competition
- **Result:** the random forest cut validation error from 29,653 to 21,857, and my Housing Prices Competition submission scored 20,987 (mean absolute error)
- **Code:** [Kaggle-Machine-Learning-Practice](https://github.com/casualmahir/Kaggle-Machine-Learning-Practice)
- **Next:** Kaggle Intermediate Machine Learning (Phase 6)

## Phase 6: Intermediate Machine Learning ✅ (finished 22 December 2026)

- **Resources used:** Kaggle Learn: Intermediate Machine Learning, scikit-learn, XGBoost, pandas
- **Key things learned:** handling missing values, encoding categorical variables, pipelines, cross-validation, gradient boosting with XGBoost, and spotting data leakage
- **Result:** compared imputation, encoding, pipeline and boosting approaches on the Iowa housing data; tuned XGBoost reached a validation error of 17,224 (default: 18,162)
- **Code:** [Kaggle-Machine-Learning-Practice](https://github.com/casualmahir/Kaggle-Machine-Learning-Practice)
- **Next:** Kaggle Feature Engineering (Phase 7)

## Phase 7: Feature Engineering ✅ (finished 25 December 2026)

**Resources:** Kaggle Learn, Feature Engineering (5 lessons with exercises)

**Key things learned:**
- Mutual information to rank features and plots to spot interactions
- Creating features: ratios, sums, counts, one-hot interactions, grouped transforms
- K-means cluster labels and centroid-distance features
- PCA: reading loadings, using components as features, spotting outliers
- Target encoding (M-estimate) and why the encoder needs its own held-out data

**Result:** Cross-validated RMSLE improved from 0.1434 (baseline) to 0.1382 with cluster-distance features. Target encoding gave no gain, and an overfitting demo scored 0.0375 on a useless feature.

**Code:** [feature-engineering/](https://github.com/casualmahir/Kaggle-Machine-Learning-Practice/tree/main/feature-engineering)

**Next:** Kaggle Intro to SQL (Phase 8)

## Phase 8: Intro to SQL ✅ (finished 27 December 2026)

**Resources:** Kaggle Learn, Intro to SQL (6 lessons with exercises, BigQuery)

**Key things learned:**
- SELECT, FROM, WHERE and text search with LIKE
- GROUP BY, HAVING, COUNT and AVG for summaries
- ORDER BY, aliases (AS) and CTEs (WITH)
- INNER JOIN across tables
- Keeping queries safe with a bytes-billed limit

**Result:** Answered real questions on public datasets, for example the busiest and slowest taxi hours in Chicago and which countries spend the most on education.

**Code:** [intro-to-sql/](https://github.com/casualmahir/Kaggle-Data-Science-Practice/tree/main/intro-to-sql)

**Next:** my first end-to-end machine learning project— Dhaka rent prediction (Phase 9)
## Phase 9: Dhaka Apartment Rent Prediction ✅ (finished 28 December 2026)

**Goal:** Predict the monthly rent of a Dhaka apartment from its neighbourhood, size, bedrooms and bathrooms.

**Data:** Kaggle "House Rent in Dhaka City" by taeefnajib (28,800 listings from bproperty.com, CC BY-NC 4.0, so learning and portfolio use only).

**What I did:**
- Cleaned text prices and areas into numbers and extracted neighbourhoods from the location text.
- Removed 13,541 exact duplicates and 2 likely typos, leaving 15,257 rows.
- Compared a neighbourhood-median baseline with XGBoost and a random forest, using cross-validation and a locked test set.
- Checked where the gain came from and how the model behaves on sub-areas it has never seen.

**Result:** Typical error 9.5% (3,276 taka) on the test set, against 21.1% for the baseline. 82% of test listings were predicted within 20% of the real rent. On unseen sub-areas the error rises to about 14.7%.

**Key things learned:**
- Duplicate rows can fake a good score, so they must be removed before splitting.
- An idea that sounds good needs a score check: my extra features did not help.
- My guess about where the gain came from was partly wrong, and testing showed it.
- Report an honest range (about 10% for known areas, about 15% for new ones), not one flattering number.

**Code:** [Dhaka-Rent-Prediction](https://github.com/casualmahir/Dhaka-Rent-Prediction)

**Next:** Kaggle Machine Learning Explainability (Phase 10)

## Phase 10: Kaggle Machine Learning Explainability ✅ (finished 29 December 2026)

- Completed all 4 exercises: permutation importance, partial dependence plots, SHAP values and advanced uses of SHAP values.
- Applied it to my own project: the Dhaka rent notebook now has a "What drives rent?" section. Size matters most (about 6,000 taka of error when shuffled), then location (sub-area and neighbourhood). Bedrooms and bathrooms add little once size is known.
- Lesson: a model should be explainable, and importance numbers show what the model uses, not what causes rent.

Next: ML theory block, then Project 3 (classification)ppp
