# Titanic Survival: Exploratory Data Analysis

Which passengers of the Titanic survived and why? A descriptive analysis of the classic Titanic dataset with Python, pandas, matplotlib and seaborn. No machine learning: the notebook answers 15 questions about the passengers, each with a chart or a number and a short written conclusion.

## Overview

The notebook looks at who was on board and which characteristics (sex, ticket class, age, fare, port of embarkation, family size, title) are linked to survival. Every block starts with a short explanation of what is done and why, and the last block ends with a conclusion on the correlation matrix.

## Key Findings

**1. About 38% of passengers survived** (342 of 891).

**2. The passenger mix.** There were 577 men and 314 women. Third class was the largest (491 passengers, against 216 in first and 184 in second class). The median age was 28, and most passengers were between about 20 and 38. About 60% (537 of 891) travelled with no relatives aboard. Fares are strongly right-skewed: the median was about 60 in first class, 14 in second and 8 in third, and a few tickets cost more than 500.

**3. Sex is the strongest factor.** About 74% of women survived against about 19% of men, which fits the "women and children first" rule.

![Survival by sex](images/survival_by_sex.png)

**4. Survival falls with ticket class:** about 63% in first, 47% in second and 24% in third class.

![Survival by ticket class](images/survival_by_class.png)

**5. The class effect is partly a composition effect.** Third class had the most men. Inside every class women and children survived much more often than men (for example, about 98% of first-class women and 49% of third-class women, against about 35% of first-class men and 12% of third-class men). Groups of children are small, so their intervals are wide.

![Survival by person type and class](images/survival_by_person_and_class.png)

**6. Age and fare.** Survival decreases with age in every class, and children have the highest chances. A higher fare goes with higher survival, except in third class, where the fare made almost no difference.

**7. Port of embarkation.** Southampton had the most passengers (644, against 168 from Cherbourg and 77 from Queenstown). Cherbourg has the highest survival rate (56%, against about 34% for Southampton and 39% for Queenstown). The notebook explains this by passenger mix: about half of the Cherbourg passengers travelled first class, while Southampton had more men and more third-class passengers. Almost no first-class passengers boarded in Queenstown.

**8. Family size.** Passengers travelling alone survived about 30% of the time. Those with 1 to 3 relatives aboard survived more often, and those with 4 or more relatives rarely did.

![Survival by number of relatives aboard](images/survival_by_family_size.png)

**9. Titles.** Passengers addressed as Mrs and Miss survived most often, and those addressed as Mr least often.

![Survival by title](images/survival_by_title.png)

**10. Correlations.** The strongest linear links with survival are ticket class (-0.34) and fare (0.26). Fare and class overlap strongly (-0.55).

![Correlation matrix](images/correlation_matrix.png)

**11. Decks.** The cabin is known for only 204 of 891 passengers (23%). Among them, decks A, B and C were occupied only by first-class passengers, and most known cabins were on decks B and C.

## Dataset

Source: the Kaggle competition [Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic/data).

| Column | Description |
|---|---|
| `PassengerId` | Passenger ID |
| `Survived` | 0 = no, 1 = yes (target of the analysis) |
| `Pclass` | Ticket class (1 = highest) |
| `Name` | Name of the passenger, includes the title |
| `Sex` | Sex |
| `Age` | Age in years |
| `SibSp` | Number of siblings and spouses aboard |
| `Parch` | Number of parents and children aboard |
| `Ticket` | Ticket number |
| `Fare` | Passenger fare |
| `Cabin` | Cabin number |
| `Embarked` | Port of embarkation: C = Cherbourg, Q = Queenstown, S = Southampton |

**Missing values.** `Age` is missing for 177 passengers, `Cabin` for 687 (about 77%) and `Embarked` for 2.

**Columns created in the notebook**

- `FamilySize` = `SibSp` + `Parch` (the number of relatives aboard).
- `Level`: the deck letter, the first character of `Cabin`.
- `Person`: `child` for passengers under 16, otherwise the value of `Sex`.
- `Title`: the title extracted from `Name`, reduced to Mr, Miss, Mrs, Master and Rare.

## What Is in the Notebook

| Section | Questions |
|---|---|
| Data loading and first look | table size, column types, basic statistics, missing values |
| Passenger profile | overall survival; sex and class; age distribution and outliers; fare distribution and skew; port of embarkation; family size; classes by deck; port, class and fare |
| Survival factors | sex; ticket class; age; fare; port of embarkation; solo travellers and families |
| Titles and decks | survival by title |
| Correlation matrix | correlations of all numeric columns, with a conclusion |

## Limitations

- `Age` is missing for 177 passengers and is not filled in: charts that use age skip those rows. In the `Person` column passengers with an unknown age are labelled by sex.
- `Cabin` is known for less than a quarter of the passengers. The deck analysis uses only rows without missing values, so it is based on a small part of the data and should be read with care.
- The data is the training part of the Titanic passengers (891 people), not everyone on board.
- The analysis is descriptive. Differences are compared without statistical tests, and the links found are associations, not proof of cause and effect.

## Project Structure

```
titanic-eda/
├── Exploratory-Analysis.ipynb
├── data/
│   └── Titanic-Dataset.csv
├── images/
├── requirements.txt
└── README.md
```

## How to Run

```bash
git clone https://github.com/dreamkeeperx/titanic-eda.git
cd titanic-eda
pip install -r requirements.txt
jupyter notebook Exploratory-Analysis.ipynb
```

