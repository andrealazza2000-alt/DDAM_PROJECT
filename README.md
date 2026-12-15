# Peer support in online mental health communities — DDAM project 2026/27

Group project for *Distributed Data Analysis and Mining* (MSc Data Science and Business Informatics, University of Pisa).
Group 06: Antonio Alberola, Antonio Bellomo, Andrea Lazzaroni.

We study **how peer support is requested, received and sustained** on Reddit, using the metadata version of the *Reddit Mental Health Dataset* (2018–2022, 20.9 M posts and comments, 67 subreddits, 13 mental health categories) and **PySpark**.

| # | question |
|---|---|
| A1 | Where do support requests go unanswered? |
| A2 | What happens after a new user's first support request receives, or does not receive, a reply? |
| A3 | How are posting intentions associated with community engagement across mental health categories? |
| M1 | What conversation profiles emerge in the first 24 hours of a support thread? (clustering: K-means vs. Bisecting K-means) |
| M2 | Can posting and reply behaviour predict the mental health category of a post? (classification: Logistic Regression vs. Random Forest, 2 data versions + baselines) |

## Setup

Requirements: **Python 3.10+** and **Java 17** (`java -version`). On Windows, Spark also needs `HADOOP_HOME` pointing to a folder with `winutils.exe`.

```bash
git clone https://github.com/andrealazza2000-alt/DDAM_PROJECT.git
cd DDAM_PROJECT
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open the notebooks with Jupyter or VS Code, using the Python interpreter of the `.venv`.

Spark runs locally (`local[4]`, 4 GB driver memory, 16 shuffle partitions). Temporary Spark files are written to `spark_tmp/`.

## Data

The data are **not** in this repository (about 5 GB).

1. Download the metadata version of the *Reddit Mental Health Dataset* (CSV) provided for the course.
2. Put the CSV file in a folder `data/` in the repository root.

Notebook 01 checks the data and saves a typed copy in Parquet format, which the other notebooks read instead of the CSV. The paths are set in the first code cell of each notebook; adjust them if your folder layout is different. The `data/` folder is ignored by Git.

## What to run, in order

Run 01 first: it prepares the data that all the other notebooks read. Then run 02–05 in any order, and 06 last, because M2 uses the thread profiles of M1.

| notebook | what it does | reads |
|---|---|---|
| `01_DataUnderstanding_Cleaning` | data understanding, quality checks, type casting, Parquet export, reply table | raw CSV |
| `02 - A1 Support Requests` | A1: unanswered support requests by category and subreddit | output of 01 |
| `03_A2` | A2: activity of new users in the 90 days after their first request | output of 01 |
| `04_A3` | A3: posting intentions and comments per post by category | output of 01 |
| `05 - M1 Conversation Clustering` | M1: clustering of first-day support threads | output of 01 |
| `06_M2` | M2: category prediction, two algorithms on two data versions, baselines | output of 01 and 05 |

The figures used in the report are saved in `code/figures/`.
`06_M2` also reads two intermediate tables from `data/clean/` (the reply table and the M1 thread profiles), produced during our local runs.

## Repository structure

```
code/        notebooks 01–06 and figures
report/      final report (PDF)
data/        local only, not on GitHub
```

## Main results

- **A1**: 20.00% of support requests receive no direct reply, up to 34.29% in *Depressive D.*
- **A2**: in r/depression, new users whose first request got a reply returned more often within 90 days (27.96% vs 24.28%).
- **A3**: venting and progress posts receive more comments per post than support requests in almost all categories.
- **M1**: four first-day conversation profiles, with follow-up rates between 0.96% and 11.38%.
- **M2**: Random Forest on the engineered features reaches a macro F1 of 0.194 (uniform baseline 0.065).
