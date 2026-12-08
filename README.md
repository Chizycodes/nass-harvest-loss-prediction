# Predicting Harvest and Post-Harvest Crop Loss in Nigeria

## Introduction

Nigeria’s National Agricultural Sample Survey (NASS) 2023 has been used to predict whether households reported harvest or post-harvest losses for a crop during the main agricultural season.

**Research question:** How well can crop, location, household and farm variables predict reported crop losses?

This project also analyses whether household and farm variables improve prediction compared with using crop and location variables only.

## Data

### Source and selection

I obtained the data from the National Bureau of Statistics (NBS) of Nigeria via its microdata catalogue. The relevant entry is:

[NASS 2023 description and data access](https://microdata.nigerianstat.gov.ng/index.php/catalog/173/study-description)

- **Study name:** National Agricultural Sample Survey 2023
- **Study reference:** NGA-NBS-NASS-2023-v01
- **File type:** Stata (`.dta`)
- **Downloaded on:** 3 October 2026
- **Stored in:** `data/raw/`

The data contains a direct question about reported crop loss alongside suitable predictor variables. Common keys also exist between the household, plot, crop and harvest tables, meaning that these tables can be merged.

This enables analysis of how including household and farm variables affects prediction beyond using crop and location variables alone. Analysis has been limited to the main agricultural season to keep the scope consistent and manageable.

There are 21 `.dta` files for this survey. For this analysis, I have used four:

| File | Used for |
|---|---|
| `1_households.dta` | Farm record-keeping and listed plot count |
| `3_Plot_mainSeason.dta` | Land tenure and irrigation infrastructure |
| `4_Crop_mainSeason.dta` | Crop and plot identifiers, and planted area |
| `5_Harvest_mainSeason.dta` | Reported losses, crop, location and household identifiers |

The modelling data comprises **334,133 household-crop entries** relating to **116,406 households**. Multiple entries can exist for one household.

The `s01b_q11` variable indicates whether households reported losses during or after harvest, including post-harvest activities, transport and storage. For modelling, the responses are encoded as:

- **0:** No reported loss
- **1:** Reported loss

**11.51%** of entries indicated reported crop losses.

## Project structure

```text
nass-postharvest-project/
├── README.md
├── data/
│   ├── raw/                 # Original Stata files
│   └── processed/
│       └── modelling_data.csv
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preparation.ipynb
│   └── 03_modelling_evaluation.ipynb
├── outputs/
└── references/
    ├── documentation.pdf
```

## Notebook sequence

Execute the notebooks in the given sequence:

| Notebook | Function |
|---|---|
| [01: Data exploration](notebooks/01_data_exploration.ipynb) | Establish aims, analyse the outcome variable and examine source tables to determine potential predictors |
| [02: Data preparation](notebooks/02_data_preparation.ipynb) | Check source data quality, summarise plot information, merge tables and output modelling data |
| [03: Modelling and evaluation](notebooks/03_modelling_evaluation.ipynb) | Build models, perform grouped validation and assess the selected model. Commentary and analysis of findings and limitations are also provided |

Together, these notebooks address all five required project phases: goal, data handling, modelling, validation and analysis.

## Methodology

Plot data is merged with crop-plot data and then summarised to household-crop level. These summaries and household variables are then merged with the harvest table.

Five models were compared:

- Simple majority-class dummy model
- Logistic regression
- Balanced logistic regression
- Balanced random forest
- Random forest with tuned tree depth and minimum leaf size

Around 20% of households are held back for final model testing. Five-fold grouped cross-validation is used within the training data. Grouping by household keeps each household’s entries together, both when separating the final test set and when creating validation folds.

Categorical variables are one-hot encoded. Numerical variables are standardised for logistic regression. Learned preprocessing is fitted within each modelling pipeline, using only the fitting data in each cross-validation fold.

Average validation F1-score is used to choose the best model among those tested. Alongside this, precision, recall and accuracy are analysed. The F1-score gives precision and recall equal importance for the loss class.

Household identifiers and survey weights are not used as predictors. The reported performance metrics are also unweighted.

## Key findings

The tuned balanced random forest model achieved the highest average validation F1-score among the tested models. Tuning was carried out using the full predictor set, and the selected model settings were:

- **Number of trees:** 200
- **Maximum depth:** 25
- **Minimum leaf size:** 10
- **Class weights:** Balanced

| Metric | Mean validation | Final test |
|---|---:|---:|
| Accuracy | 0.707 | 0.712 |
| Precision | 0.233 | 0.239 |
| Recall | 0.674 | 0.688 |
| F1-score | 0.346 | 0.355 |

Whilst the model successfully identified **68.8% of reported-loss entries**, **76.1% of its loss alerts were incorrect**, representing false positives.

Including household and farm predictor variables improved model performance, increasing average validation F1-score from **0.307 to 0.346** under the selected forest settings. These settings were selected using the full predictor set and were not tuned separately for each predictor subset.

Permutation importance analysis revealed that the model relied most strongly on **state**, followed by **crop planted area**.

## Limitations

The outcome variable relates to household-reported losses, so these reports may contain inaccuracies.

Model performance varies by crop and zone.

Performance metrics describe unweighted household-crop entries and do not represent national population estimates.

Predictive relationships and permutation importance do not establish the causes of crop losses.

Although this model provides some useful predictive information, frequent false alarms limit its suitability for informing costly action.

## Executing the project

### 1. Set up the workspace

Within VS Code, set the `nass-postharvest-project` folder as the workspace.

The project’s `.vscode/settings.json` file specifies that notebooks should use the project root folder as their working directory. Consequently, all data file paths are relative to this folder.

### 2. Set up the Python environment

The notebooks record Python **3.12.7**.

Install the required packages in the Python environment corresponding to your notebook kernel:

```bash
python -m pip install -r requirements.txt
```

### 3. Include the source data

Store the original survey `.dta` files in the `data/raw/` folder.

Do not alter the original data. Notebook 02 produces the processed modelling data.

### 4. Execute the notebooks

Choose an appropriate Python kernel, then execute each notebook from 01 to 03.

Provided their input files are available, each notebook can be executed independently. Notebook 03 requires the CSV file produced by notebook 02.

Re-executing notebook 02 will overwrite `data/processed/modelling_data.csv`.

## Data source

National Bureau of Statistics, Nigeria. National Agricultural Sample Survey (NASS 2023)-v1.0.

Details of variables and data can be found in the [survey documentation](references/documentation.pdf).