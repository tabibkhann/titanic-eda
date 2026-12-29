# Titanic Exploratory Data Analysis (EDA)

## Project Overview

This project explores the Titanic passenger dataset to understand passenger characteristics, data quality, and factors associated with survival.

## Objectives

- Inspect and summarize the dataset.
- Identify missing values and explore data distributions.
- Analyze survival rates across passenger classes and sex.
- Explore passenger titles extracted from names.
- Investigate family relationships and age patterns.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Analysis

The notebook includes data inspection, missing-value analysis, descriptive statistics, visualizations, survival-rate comparisons, passenger-title analysis, and family-related feature exploration.

## Key Findings

Overall, 342 of the 891 passengers in the dataset (38%) survived.

| Group | Survival rate |
|---|---|
| Women | 74% |
| Men | 19% |
| 1st class | 63% |
| 2nd class | 47% |
| 3rd class | 24% |

- **Sex and class made the biggest difference.** Women survived at about four times the rate of men, and 1st class passengers at more than twice the rate of 3rd class.
- **Titles add detail that sex alone hides.** Boys with the title Master survived far more often (58%) than men with the title Mr (16%).
- **Small families did best.** 58% of passengers with one to three relatives on board survived, against 30% of those travelling alone and 16% of those with four or more relatives. The largest groups are small, so their rates are less certain.
- **Two columns have a lot of missing data.** Age is missing for 177 passengers (20%) and Cabin for 687 (77%). Average age differs clearly by title, from about 5 for Master to 36 for Mrs, so title could be used to fill in missing ages.

These are patterns in the data, not proof of cause: sex, class and family size overlap with each other.

## Dataset

The analysis uses the Titanic training dataset, commonly available through the Kaggle Titanic competition.

Download the dataset from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data). Place `train.csv` in the notebook's working directory before running the notebook.

## How to Run

1. Download or clone this repository.
2. Obtain the dataset described above.
3. Open `titanic_data_eda.ipynb` in Google Colab or Jupyter Notebook.
4. Ensure `train.csv` is accessible at the path expected by the notebook.
5. Run the notebook cells in order.
