
# Dataset Files

This project uses the 2023 STATS19 Road Safety Open Data published by the UK Department for Transport (DfT).

## Official Source

https://www.gov.uk/government/statistical-data-sets/road-safety-open-data

Download the three 2023 CSV files and place them directly inside this directory.

## Required Files

| File | Records | Columns | Purpose |
|---|---:|---:|---|
| `dft-road-casualty-statistics-collision-2023.csv` | 104,258 | 44 | Primary collision-level dataset |
| `dft-road-casualty-statistics-vehicle-2023.csv` | 189,815 | 32 | Vehicle information |
| `dft-road-casualty-statistics-casualty-2023.csv` | 132,977 | 24 | Casualty information |

The record counts refer to the files used in Assignment 3.

## Dataset Information

- `collision_index` is used to link records across the datasets.
- One collision may have multiple vehicle and casualty records.
- Vehicle records must be aggregated before joining them to the Collision dataset.
- Casualty severity describes an outcome and will not be used as a predictor.
- Numeric codes must be interpreted using the official DfT data guide.

## Data Storage

The original CSV files are not included in the public GitHub repository. This keeps the repository lightweight and avoids unnecessary redistribution of raw data.

Place all three CSV files in this directory for local analysis. Keep the original filenames unchanged.
