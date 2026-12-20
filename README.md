# Intelligent Road Accident Severity Prediction Using Machine Learning

## Repository

**GitHub:** [Road Accident Severity Prediction](https://github.com/MohYounissSarwari/Road-Accident-Severity-Prediction)

**Course:** Data Science (Theory)  
**Programme:** BS Software Engineering  
**Class:** SE-2024  
**Semester:** Fall 2026  

## Group Members

- Mohammad Youniss Sarwari — F24608062
- Yahia Habibi — F24608065

**Submitted to:** Lec. Syeda Hafsa Ali

---

## Project Overview

This project studies factors associated with the severity of reported road collisions using the UK Department for Transport (DfT) STATS19 Road Safety Open Data for 2023.

The project is a supervised multiclass classification task. The target variable is `collision_severity`, with three classes:

- Fatal
- Serious
- Slight

The Collision dataset is the primary modelling dataset because each row represents one collision. Vehicle and Casualty datasets are used for additional analysis. Vehicle information is included only after aggregation by `collision_index`. Casualty outcome fields are not used as model predictors.

This project is a retrospective analysis of recorded collisions. It is not a real-time accident prediction or warning system.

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
[UK Department for Transport – Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)

Download the following CSV files and place them in the `data/` directory:

- `dft-road-casualty-statistics-collision-2023.csv`
- `dft-road-casualty-statistics-vehicle-2023.csv`
- `dft-road-casualty-statistics-casualty-2023.csv`

Raw CSV files are excluded from this public repository. See `data/README.md` for dataset instructions.

## Project Structure

```text
Road-Accident-Severity-Prediction/
│
├── data/
│   └── README.md
│
├── notebooks/
│   ├── Assignment_3_EDA.ipynb
│   └── Assignment_3_and_4_Road_Accident_Severity_Prediction_Improved.ipynb
│
├── src/
│
├── reports/
│   ├── Assignment_3_Report.pdf
│   └── Assignment_4_Report.pdf
│
├── README.md
├── requirements.txt
└── .gitignore
```

**Note:** The original Assignment 3 notebook is retained for reference. The new combined notebook contains the work for both Assignment 3 and Assignment 4, including data understanding, exploratory data analysis, data preparation, feature engineering, model development, evaluation and error analysis.

The reports directory contains the separate reports submitted for Assignment 3 and Assignment 4.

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

Clone the repository:

```bash
git clone https://github.com/MohYounissSarwari/Road-Accident-Severity-Prediction.git
```

Move into the project directory:

```bash
cd Road-Accident-Severity-Prediction
```

Install the required Python packages:

```bash
python -m pip install -r requirements.txt
```

## Running the Project

Open the notebooks in Google Colab or Jupyter Notebook.

- **Original Assignment 3:** Open `Assignment_3_EDA.ipynb` for the initial data understanding and exploratory data analysis work.
- **Combined Assignment 3 and 4:** Open `Assignment_3_and_4_Road_Accident_Severity_Prediction_Improved.ipynb` for the complete workflow covering both assignments.

In Google Colab, upload the three CSV files when prompted. For local Jupyter execution, place the CSV files in the `data/` directory and use the appropriate relative data paths.

## Current Project Progress

### Assignment 3 – Problem Definition, Data Understanding and Requirements

- Problem definition and project scope
- Stakeholder analysis
- Data acquisition and documentation
- Data quality assessment
- Exploratory data analysis
- Hypothesis development
- Project requirements
- Repository documentation

**Report:** `Assignment_3_Report.pdf`

### Assignment 4 – Design, Modelling and Preliminary Results

- Data preparation and feature engineering
- Leakage-safe preprocessing pipeline
- Majority-class reference baseline
- Logistic Regression
- Decision Tree
- Random Forest
- Model training and comparison
- Model evaluation and confusion matrices
- Error analysis
- Trade-off and risk assessment

**Report:** `Assignment_4_Report.pdf`

### Final Complex Computing Problem (CCP)

The project will continue with final model improvement, evaluation, impact assessment and documentation as part of the final CCP submission.

## Initial Data Findings

The Collision dataset contains the following severity distribution:

| Severity | Records | Percentage |
|---|---:|---:|
| Fatal | 1,522 | 1.46% |
| Serious | 23,438 | 22.48% |
| Slight | 79,298 | 76.06% |

The target classes are imbalanced. Therefore, model evaluation includes macro-F1, class-wise precision and recall, with particular attention to Fatal-class recall.

## Important Data Considerations

- Interpret special numeric codes using the official DfT data guide.
- Aggregate Vehicle records before joining them to the Collision dataset.
- Do not use casualty severity or severity-derived fields as model predictors.
- Review post-collision information before feature selection.
- Treat EDA findings as associations rather than proof of causation.
- Limit conclusions to the coverage of the selected 2023 dataset.
- Keep the test dataset separate from model training and validation.

## References

1. UK Department for Transport – [Road Safety Open Data](https://www.gov.uk/government/statistical-data-sets/road-safety-open-data)
2. DfT – [Road Casualty Statistics Overview and Coverage](https://www.gov.uk/government/publications/road-accidents-and-safety-statistics-notes-and-definitions/road-casualty-statistics-overview-and-coverage)
3. DfT – [Road Accident and Safety Statistics Guidance](https://www.gov.uk/guidance/road-accident-and-safety-statistics-guidance)
4. Scikit-learn – [Official Documentation](https://scikit-learn.org/stable/)

## Repository Updates

This repository will be updated throughout the Final CCP submission. Further updates may include improved models, final evaluation results, source code, reports, presentation slides and additional documentation.
