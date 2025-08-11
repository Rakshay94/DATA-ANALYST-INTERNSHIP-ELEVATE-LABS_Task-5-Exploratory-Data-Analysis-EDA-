# EDA_Titanic

Project: Exploratory Data Analysis (EDA) on the Titanic dataset.

Structure:
```
EDA_Titanic/
│── dataset/            # Optionally place 'titanic.csv' here (not included). Notebook downloads it automatically.
│── notebook/           # Jupyter Notebook (.ipynb) with full EDA code and visualizations
│── report/             # Report (Markdown and PDF placeholder) summarizing findings
│── screenshots/        # Saved chart images produced by the notebook
│── README.md           # This file
```

How to run:
1. Open `notebook/Titanic_EDA.ipynb` in Jupyter Lab / Notebook / VS Code and run all cells.
2. The notebook will attempt to download the Titanic CSV from a public raw GitHub URL. If you already have `train.csv`, place it in the `dataset/` folder and the notebook will prefer the local copy.
3. All plots are saved to `screenshots/` and a Markdown report is placed in `report/` (report.pdf created if reportlab is available).

Notes:
- The notebook is fully commented and includes EDA steps: data overview, missing value handling, univariate, bivariate, multivariate analyses, and a summary of findings ready for your internship submission.
- If you need a different dataset or want the Kaggle version, download `train.csv` from Kaggle and place it into `dataset/` before running.