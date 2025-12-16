# Titanic Survival Analysis

This repository contains a small Titanic survival prediction project implemented as a Jupyter notebook. The goal is to explore the Titanic dataset, perform feature engineering, train simple models, and generate a submission for Kaggle's Titanic competition.

Contents
- [train.csv](train.csv) — training dataset with labels
- [test.csv](test.csv) — test dataset for generating predictions
- [gender_submission.csv](gender_submission.csv) — example submission file
- [main.ipynb](main.ipynb) — the analysis and modeling notebook

Quick setup (Windows PowerShell)

```powershell
python -m venv .venv
& .\.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook main.ipynb
```

What the notebook does
- Exploratory data analysis (EDA) and visualizations
- Basic data cleaning and feature engineering
- Train one or more classification models (e.g., Logistic Regression, Random Forest)
- Evaluate models using cross-validation and simple metrics
- Create a `submission.csv` for Kaggle containing `PassengerId` and `Survived`

Recommended Python packages
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- jupyter

How to generate a submission
1. Open and run the notebook: `main.ipynb`.
2. After training, run the prediction cell on `test.csv` to produce a DataFrame with `PassengerId` and `Survived`.
3. Save it as CSV:

```python
submission.to_csv('submission.csv', index=False)
```

Next steps / ideas
- Add a `requirements.txt` (use `pip freeze > requirements.txt` when ready)
- Try additional models and stack ensembles
- Add unit tests or a small script to run training end-to-end

License
This project is intended for learning and experimentation. Add a license if you plan to publish it publicly.
