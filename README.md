
# Intelligent Road Accident Severity Prediction Using Machine Learning

## Repository
GitHub: [[Road Accident Severity Prediction](https://github.com/MohYounissSarwari/Road-Accident-Severity-Prediction)]

**Course:** Data Science (Theory)  
**Programme:** BS Software Engineering  
**Class:** SE-2024  
**Semester:** Fall 2026

## Group Members

- Mohammad Youniss Sarwari — F24608062
- Yahia Habibi — F24608065

**Submitted to:** Lec. Syeda Hafsa Ali

## Project Overview

This project studies factors associated with the severity of reported road collisions using the UK Department for Transport (DfT) STATS19 Road Safety Open Data for 2023.

The project is a supervised multiclass classification task. The target variable is `collision_severity`, with three classes: Fatal, Serious and Slight.

The Collision dataset is the primary modelling dataset because each row represents one collision. Vehicle and Casualty datasets are used for additional analysis. Vehicle information will only be included after aggregation by `collision_index`. Casualty outcome fields will not be used as predictors.

This is a retrospective analysis of recorded collisions. It is not a real-time accident prediction or warning system.

## Dataset

The project uses three datasets from the 2023 STATS19 collection.

| Dataset | Records | Columns |
|---|---:|---:|
| Collision | 104,258 | 44 |
| Vehicle | 189,815 | 32 |
| Casualty | 132,977 | 24 |
| **Total** | **427,050** | **100** |

These are records from three separate tables, not 427,050 unique collisions.

**Official dataset source:**  
https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

Download the following CSV files and place them in the `data/` directory:

- `dft-road-casualty-statistics-collision-2023.csv`
- `dft-road-casualty-statistics-vehicle-2023.csv`
- `dft-road-casualty-statistics-casualty-2023.csv`

Raw CSV files are excluded from this public repository. See `data/README.md`.

## Project Structure

```text
Road-Accident-Severity-Prediction/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── Assignment_3_EDA.ipynb
│
├── src/
│
├── reports/
│   └── Assignment_3_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Git and GitHub

## Installation

Install the required Python packages using:

```bash
python -m pip install -r requirements.txt
```

## Running the Project

Open the notebook in Google Colab or Jupyter Notebook.

In Google Colab, select the three CSV files when the upload dialog appears. For local Jupyter execution, place the CSV files in the `data/` directory and use the appropriate relative data path.

## Current Project Progress

### Assignment 3

- Problem definition and project scope
- Stakeholder analysis
- Data acquisition and documentation
- Data quality assessment
- Exploratory data analysis
- Hypothesis development
- Project requirements
- Repository documentation

### Assignment 4 and Final CCP

- Data preparation and feature engineering
- Leakage-safe preprocessing pipeline
- Majority-class reference baseline
- Logistic Regression
- Decision Tree
- Random Forest
- Model evaluation and comparison
- Error analysis
- Final impact assessment and documentation

## Initial Data Findings

The Collision dataset contains:

| Severity | Records | Percentage |
|---|---:|---:|
| Fatal | 1,522 | 1.46% |
| Serious | 23,438 | 22.48% |
| Slight | 79,298 | 76.06% |

The target classes are imbalanced. Model evaluation will therefore include macro-F1 and class-wise recall, with particular attention to Fatal-class recall.

## Important Data Considerations

- Interpret special numeric codes using the official DfT data guide.
- Aggregate Vehicle records before joining them to the Collision dataset.
- Do not use casualty severity or severity-derived fields as model predictors.
- Review post-collision information before feature selection.
- Treat EDA findings as associations rather than proof of causation.
- Limit conclusions to the coverage of the selected 2023 dataset.

## References

1. UK Department for Transport — https://www.gov.uk/government/statistical-data-sets/road-safety-open-data
2. DfT Road Casualty Statistics Overview — https://www.gov.uk/government/publications/road-accidents-and-safety-statistics-notes-and-definitions/road-casualty-statistics-overview-and-coverage
3. DfT Road Safety Statistics Guidance — https://www.gov.uk/guidance/road-accident-and-safety-statistics-guidance
4. Scikit-learn Documentation — https://scikit-learn.org/stable/

## Repository Updates

This repository will be updated throughout Assignment 4 and the Final CCP. New notebooks, source code, reports, model results and documentation will be added as the project progresses.
