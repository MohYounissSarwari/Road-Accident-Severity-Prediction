# Dataset Files

This project uses the **2023 STATS19 Road Safety Open Data**, published by the UK Department for Transport (DfT), for road accident severity analysis.

## 1. Official Data Source

**Source:** UK Department for Transport (DfT)

**Official Dataset Link:**  
https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

Download the three 2023 CSV files from the official source and place them directly inside this `data` directory.

## 2. Required Dataset Files

The following files were used in Assignments 3 and 4.

| File Name | Records | Columns | Purpose |
|---|---:|---:|---|
| `dft-road-casualty-statistics-collision-2023.csv` | 104,258 | 44 | Primary collision-level information |
| `dft-road-casualty-statistics-vehicle-2023.csv` | 189,815 | 32 | Information about vehicles involved in collisions |
| `dft-road-casualty-statistics-casualty-2023.csv` | 132,977 | 24 | Information about casualties involved in collisions |

**Note:** These record counts refer to the original CSV files used in this project. The total number of rows across the three files does not represent unique collisions because vehicle and casualty records can contain multiple entries for one collision.

## 3. Dataset Relationships

The three datasets are related through the `collision_index` field.

- **Collision dataset:** Contains one record for each reported personal-injury collision.
- **Vehicle dataset:** May contain multiple vehicle records for one collision.
- **Casualty dataset:** May contain multiple casualty records for one collision.

Vehicle records are aggregated at the collision level before being joined with the Collision dataset. This prevents a single collision from appearing multiple times in the modelling dataset because of multiple vehicle records.

Casualty information is examined for data understanding where appropriate. However, casualty outcomes and other information that would reveal the collision's outcome are not used as model predictors.

## 4. Target Variable

The target variable is `accident_severity`, which represents the recorded severity of a collision.

| Code | Severity |
|---|---|
| 1 | Fatal |
| 2 | Serious |
| 3 | Slight |

The project treats this as a three-class classification problem.

## 5. Data Preparation and Usage

The datasets are used in the following stages:

1. **Data Understanding (Assignment 3):** Inspect the datasets, understand their structure, check data quality, identify missing values and duplicates, and perform exploratory data analysis.
2. **Data Integration (Assignment 4):** Aggregate vehicle information using `collision_index` and combine it with the primary Collision dataset.
3. **Data Cleaning:** Handle missing and invalid values and prepare suitable features for modelling.
4. **Feature Engineering:** Create useful collision-level features, such as collision month and hour, and selected vehicle-related features.
5. **Model Development:** Use the prepared data to train and evaluate machine learning models.

All preprocessing steps, including missing-value imputation, encoding, and feature scaling, are performed within the modelling pipeline to reduce data leakage.

## 6. Data Quality and Limitations

The original datasets are checked for:

- Missing and invalid values.
- Duplicate records.
- Outliers and unusual numeric values.
- Class imbalance in the target variable.
- Special numeric codes used to represent unknown or unavailable information.

Numeric codes must be interpreted according to the official DfT data guide. They should not automatically be treated as ordinary numeric values.

The dataset contains police-reported personal-injury collisions on public roads in Great Britain. It does not represent every road incident, near miss, or unreported collision.

## 7. Data Storage and GitHub Policy

The original CSV files are **not included in the public GitHub repository**. This keeps the repository lightweight and avoids unnecessary redistribution of raw data.

To run the notebooks locally:

1. Download all three 2023 CSV files from the official DfT source.
2. Place them directly inside this `data` directory.
3. Keep their original filenames unchanged.
4. Run the project notebooks from the repository.

The notebooks expect the files to be available in this directory.

## 8. Important Notes

- Do not rename the original CSV files.
- Do not manually modify the original source datasets.
- Keep raw datasets separate from processed data and model outputs.
- Use the official DfT documentation to understand variable definitions and coded values.
- Do not use casualty outcomes or target-derived information as input features.
