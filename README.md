# Premier League Match Outcome Prediction

## 1. Project Summary

This project investigates the use of machine learning to predict English Premier League match outcomes: Home Win (H), Draw (D), or Away Win (A).

Historical match results from 2000 to 2026 were combined with current-season data. Following data cleaning and feature engineering, 68 numerical features were developed to represent teams' recent and venue-specific performances.

Several classification models were evaluated using a chronological data split. The selected model was an Expanded Logistic Regression model, achieving **49.11% accuracy** and a **44.77% macro F1-score** on the final test dataset of 1,240 matches.

The project also explores the challenges of predicting draws and the limitations of football match prediction.

## 2. Files and Folder Structure


premier-league-match-outcome-prediction/
├── datasets/
│   └── current_dataset.csv
|   └── historical_dataset.csv
│
├── premier_league_masters.csv
│
├── Premier League Match Outcome Prediction.ipynb
│
├── Project Report.pdf
│
├── Project Presentation.pptx
│
├── final_pl_match_outcome_model.joblib
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```

## 3. File and Variable Descriptions

- **H:** Home team win.
- **D:** Draw.
- **A:** Away team win.
- **Home features:** Performance statistics relating to the home team.
- **Away features:** Performance statistics relating to the away team.
- **Rolling features:** Statistics calculated from a team's previous 5, 10 or 20 matches.
- **Goal difference:** Goals scored minus goals conceded.

The engineered features use previous match information to avoid using future results when predicting a fixture.

## 4. Data Processing and Analysis

The project was developed using **Python** in Jupyter Notebook.

Key libraries include:

- pandas and NumPy – data cleaning and manipulation.
- Matplotlib and Seaborn – exploratory data analysis and visualisation.
- scikit-learn – preprocessing, model training and evaluation.
- joblib – saving the trained model.

The workflow included data cleaning, exploratory analysis, feature engineering, chronological splitting, model comparison and final evaluation.

## 5. Data Sources

The project uses data from the following sources:

- [RezaGooner – English Premier League Match Dataset](https://github.com/RezaGooner/english-premier-league-match-dataset)
- [Open-Matchday](https://github.com/oladeeayo/open-matchday)

The datasets were combined to create a collection of 9,980 Premier League matches covering 19 August 2000 to 8 November 2026.

Raw datasets are not included in this repository. Please refer to the original sources for data access and usage conditions.