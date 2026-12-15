# Support Requests on Reddit — Reddit Mental Health Dataset

Group project for **Distributed Data Analysis and Mining** (University of Pisa, A.Y. 2026/2027).

**Authors:** Antonio Alberola, Antonio Bellomo, Andrea Lazzaroni

We analyse the metadata version of the *Reddit Mental Health Dataset* (2018–2022, 67 subreddits, 13 mental health categories, about 20.9 million posts and comments) with Apache Spark (PySpark DataFrame API and Spark ML).

## Questions

| ID | Question | Notebook |
|---|---|---|
| — | Data understanding, quality checks and preparation | `01_DataUnderstanding_Cleaning.ipynb` |
| A1 | Where do support requests go unanswered? | `02_A1.ipynb` |
| A2 | What happens after a new user's first support request receives, or does not receive, a reply? | `03_A2.ipynb` |
| A3 | How are posting intentions associated with community engagement across categories? | `04_A3.ipynb` |
| M1 | What conversation profiles emerge in the first 24 hours of a support thread? (K-means, Bisecting K-means) | `05_M1.ipynb` |
| M2 | Can posting and reply behaviour predict the mental health category of a post? (Logistic Regression, Random Forest) | `06_M2.ipynb` |

## Repository structure

```
.
├── code/                 # one notebook per question, run in order
│   ├── 01_DataUnderstanding_Cleaning.ipynb
│   ├── 02 - A1 Support Requests.ipynb
│   ├── 03_A2.ipynb
│   ├── 04_A3.ipynb
│   ├── 05 - M1 Conversation Clustering.ipynb
│   ├── 06_M2.ipynb
│   └── figures/          # figures produced by the notebooks
├── report/               # project report and presentation slides
├── data/                 # dataset, kept locally (not in the repository)
├── requirements.txt
└── README.md
```

## Data

The dataset is not included in the repository because of its size (about 5 GB) and its terms of use. Place the CSV file in the `data/` folder at the root of the repository (the notebooks look for `data/` next to them or one level up):

```
data/mh_disorder_reddit_dataset_shareable.csv
```

Notebook `01` converts it to Parquet (`data/reddit_mh_parquet`) and saves intermediate tables in `data/clean/`, which the other notebooks read.

## How to run

1. Install Java 17 and Python 3.13, then the packages:
   ```
   pip install -r requirements.txt
   ```
2. On Windows, Spark needs `winutils`: set `HADOOP_HOME` (default used by the notebooks: `C:\hadoop`).
3. Open the notebooks from the `code/` folder and run them **in order**: `01` → `02` → `03` → `04` → `05` → `06`.
   `05_M1` must run before `06_M2`, because it saves the thread profiles used as features.

Spark runs in local mode (`local[4]`, 4 GB driver memory). The cross-validation in `06_M2` takes about one hour on a laptop.

## Main results

- **A1:** 20.00% of support requests receive no direct reply, 34.29% in Depressive D.
- **A2:** in r/depression, new users whose first request got a reply returned more often within 90 days (27.96% vs 24.28%).
- **A3:** venting and progress posts receive more comments per post than advice requests in almost all categories.
- **M1:** four first-day conversation profiles, with follow-up rates between 0.96% and 11.38%.
- **M2:** the best model (Random Forest with engineered features) reaches a macro F1 of 0.194 over 13 categories, against 0.065 for a uniform random baseline.

The full methodology and discussion are in the project report.
