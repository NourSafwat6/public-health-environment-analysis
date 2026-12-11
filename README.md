# Public Health & Environment Analysis

A collaborative data science project investigating the relationships between air pollution (PM2.5), urbanization, healthcare expenditure, and life expectancy across countries.

## Overview

- Study period: 2000–2015
- Original team dataset: 2,938 country-year records, 25 merged columns, 193 countries
- Tools: Python, Pandas, NumPy, Requests, Matplotlib, Seaborn, Scikit-learn, SciPy, Jupyter / Google Colab
- Approach: observational data analysis, not a predictive or causal model

## Research questions

- How are air pollution and urbanization associated with life expectancy?
- Which health and socioeconomic factors have the strongest linear associations?
- How does life expectancy differ between developed and developing countries, and change over time?

## Data sources

| Source | Format | Reference |
| --- | --- | --- |
| Life Expectancy (WHO), hosted on Kaggle | CSV | [Dataset](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who) |
| World Bank – PM2.5 | JSON API | [EN.ATM.PM25.MC.M3](https://data.worldbank.org/indicator/EN.ATM.PM25.MC.M3) |
| World Bank – Urban population (% of total) | JSON API | [SP.URB.TOTL.IN.ZS](https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS) |

Data rights remain with the respective providers. World Bank open data is generally available under CC BY 4.0, subject to the applicable indicator terms and third-party exceptions ([terms](https://www.worldbank.org/en/about/legal/terms-of-use-for-datasets)). Check the Kaggle dataset's original license and both indicator terms before redistributing any data. Raw data is not included with these reconstructed files.

## Methodology

1. Collect and cache CSV and JSON data.
2. Harmonize country names using country codes and merge by country code and year (left join).
3. Audit and clean the dataset; flag invalid values and use IQR to identify possible outliers.
4. Compare median and KNN (5 neighbors) imputation on a fixed 20% holdout of known expenditure values.
5. Explore distributions, development groups and time trends; visualize associations.
6. Compute Pearson correlations and Welch's t-test on country-level averages.
7. Evaluate missing-data bias and document limitations.

## Results from the original team run

| Factor | Pearson r with life expectancy |
| --- | ---: |
| Schooling | +0.7520 |
| Adult Mortality | −0.6964 |
| Urbanization | +0.6437 |
| GDP | +0.4615 |
| PM2.5 | −0.2876 |
| Total expenditure | +0.2293 |

KNN imputation filled 226 missing expenditure values; its MAE was 1.5310 versus 2.0007 for median imputation. The average life expectancy in developed and developing groups was 79.20 and 67.11 years, respectively. The country-level Welch test (32 developed, 151 developing countries) returned t = 13.3618 and p ≈ 2.2863 × 10⁻²⁶.

These are recorded original-run results, not outputs from a new execution. Updated API data may change the results.

## My contribution

**Nour Safwat — Data Cleaning & Preprocessing.** My assigned work focused on standardizing column names, handling invalid values, checking duplicates, auditing the dataset and identifying potential outliers using the IQR method. This is a team project, shared with the team's permission; the analysis reflects collective work.

## How to run

1. Clone or download this repository and open it as your working directory.
2. Install dependencies: `pip install -r requirements.txt` (versions were recorded in the team's Colab session; compatibility in a new environment has not been verified). Use an existing Jupyter or Colab environment.
3. Open `Public_Health_Environment.ipynb` and run the cells in order. In Colab, upload the project files into the current runtime first.
4. If you have the original raw files, place them in `data/raw/` under the names shown below. Otherwise the notebook attempts to retrieve them from the original providers (internet access and any provider authentication may be required).
5. Generated tables will be written to `data/processed/`.

```text
Public_Health_Environment.ipynb
README.md
requirements.txt
data/
  raw/
    WHO_Life_Expectancy.csv
    PM25.json
    Urbanization.json
  processed/
```

## Limitations & ethics

Missing values differ across development groups; estimates can introduce bias, plausible outliers are retained, and missing life expectancy values are excluded from relevant analyses. Ten developing countries lacked life expectancy values for the country-level test. Country-level observations are not individual outcomes; repeated years and confounding limit interpretation. Correlation does not establish causation.

## Reproducibility and AI disclosure

The accompanying notebook is reconstructed from the team's original chat-assisted implementation; the original executed Colab notebook was not available for this export. It contains no fabricated output. Prefer the original executed notebook if available. ChatGPT assisted with code suggestions, debugging and documentation. The team ran the original analysis and inspected the reported outputs; this reconstructed version has only been checked for notebook structure and Python syntax, not executed against the source datasets.
