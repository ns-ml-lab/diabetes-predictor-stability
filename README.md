# Temporal Stability of Factors Associated With Self-Reported Diabetes Among BRFSS Respondents, 2015 to 2023

An unweighted complete-case analysis of five U.S. Behavioral Risk Factor
Surveillance System (BRFSS) surveys: 2015, 2017, 2019, 2021 and 2023.

NS ML Lab. MS Data Science, University of Arizona.

## Results

A diabetes risk score is built once and then used for years. That works only
if the characteristics associated with diabetes when it was built are still
associated with it later. This project checks 17 characteristics across five
surveys and 1,281,998 respondents.

- **12 of 17 predictors were stable**, 1 showed no association, and 4 were
  classed as changed in whole or in part.
- **Body mass index (BMI, kg/m²) is the one clear change.** Compared with a
  BMI of 25, the odds of diabetes at a BMI of 35 fell from 2.51 in 2015 to
  1.98 in 2023, and the value was lower at every survey in between.
- **A simple model was enough.** Logistic regression on 14 predictors, with a
  curved effect of BMI, matched a random forest (cross-validated AUC 0.826
  against 0.826 on the 2015 training data).
- **Discrimination declined slightly.** On held-out test data the AUC went
  from 0.826 in 2015 to 0.813 in 2023.

![Largest yearly odds ratio divided by the smallest, for each of the 17 predictors](results/figures/fig-stability-summary-1.png)

*Largest change across survey years in the association of each predictor
with diabetes: the largest yearly adjusted odds ratio divided by the
smallest, for the predictor's most-changed category. The dashed line marks
the limit of 1.2 used by the stability rule. A predictor left of the line is
still classed as changed when one of its odds ratios lies on the other side
of 1 in some year, as for days of poor physical health.*

The full report is [`report/report.pdf`](report/report.pdf).

## Question

Among adults who gave complete answers to the BRFSS in 2015, 2017, 2019, 2021
and 2023, is the adjusted, unweighted association between each of 17
characteristics and self-reported diabetes the same in every survey year?

## Method

1. **Data preparation.** Keep the 17 predictors present in all five years,
   correct a coding error in the 2017 cholesterol check against the original
   CDC file, align the education and income categories across years, and
   split each year 80/20 into training and test data, stratified by diabetes
   status.
2. **Exploration.** Training data only.
3. **Model selection.** Six models (linear regression, logistic regression,
   logistic regression with a natural spline for BMI, group lasso, logistic
   regression on the predictors the lasso kept, random forest) compared by
   nested, stratified 10-fold cross-validation on the 2015 training data.
   The simplest model within one standard error of the best AUC is chosen.
4. **Evaluation by year.** The chosen model is refitted in each survey year,
   cross-validated, and scored once on that year's test data.
5. **Stability.** A model with all 17 predictors is fitted in each year. A
   predictor is called stable if its adjusted odds ratio is on the same side
   of 1 in all five years and the largest yearly value is no more than 1.2
   times the smallest.

## Repository contents

| Path | Contents |
|---|---|
| `analysis/01_prepare_data.qmd` | Reads the raw files, applies the 2017 correction, aligns categories, writes the training and test data. |
| `analysis/02_eda.qmd` | Exploratory analysis on the training data. |
| `analysis/03_modeling.qmd` | Model selection, yearly evaluation, stability analysis, test evaluation. |
| `report/report.qmd`, `report/report.pdf` | The written report and its source. |
| `results/slide_results.rds`, `results/slide_eda_results.rds` | Saved result tables that the report reads. |
| `results/figures/` | Figures written by the analysis files. |
| `SESSION_INFO.md` | Software versions. |

No survey data are stored in this repository.

## How to reproduce

### 1. Software

R with the packages `tidyverse`, `flextable`, `haven`, `grpreg`, `ranger`,
`knitr` and `rmarkdown` (`splines` and `scales` come with R and the
tidyverse), [Quarto](https://quarto.org), and a LaTeX installation for the
PDF report (for example `quarto install tinytex`).

```r
install.packages(c("tidyverse", "flextable", "haven", "grpreg", "ranger", "knitr", "rmarkdown"))
```

### 2. Data

Download the five files of the Kaggle dataset
[Diabetes Health Indicators (BRFSS 2015-2023)](https://www.kaggle.com/datasets/vanthieu/diabetes-health-indicators-brfss-2015-2023)
into `data/raw/`:

```
data/raw/cdc_brfss_diabetes_2015.csv
data/raw/cdc_brfss_diabetes_2017.csv
data/raw/cdc_brfss_diabetes_2019.csv
data/raw/cdc_brfss_diabetes_2021.csv
data/raw/cdc_brfss_diabetes_2023.csv
```

Download the CDC 2017 BRFSS data file in SAS transport format,
`LLCP2017XPT.zip`, from the
[CDC 2017 BRFSS data page](https://www.cdc.gov/brfss/annual_data/annual_2017.html)
into `data/raw/cdc/` and leave it zipped:

```
data/raw/cdc/LLCP2017XPT.zip
```

Create the output folders `data/processed/train/` and `data/processed/test/`
if they do not exist.

### 3. Render

Run these commands from the repository root, in this order:

```
quarto render analysis/01_prepare_data.qmd
quarto render analysis/02_eda.qmd
quarto render analysis/03_modeling.qmd
quarto render report/report.qmd
```

The last command writes `report/report.pdf`. It reads only the saved files
in `results/`, so it can be run on its own without the data.

Runtime was not recorded. `03_modeling.qmd` runs nested cross-validation and
a 500-tree random forest on about 200,000 respondents per year, so expect it
to take much longer than the other files. It saves its cross-validation and
test results in `results/` and reuses them on later renders; delete those
files to recompute from scratch.

## Limitations

- **Not nationally representative.** Respondents with any missing answer were
  removed by the dataset's author (53.9% to 62.9% of CDC records remain) and
  no survey weights are used. The results describe these respondents, not
  the U.S. adult population.
- **Associations, not causes.** Each survey is taken at one point in time.
- **Self-reported outcome.** Undiagnosed diabetes is recorded as no diabetes.
- **The stability limit of 1.2 is a judgment**, not a statistical test.
- **Odds ratios below 1 for smoking history and poor mental health days**
  come from fully adjusted models and are not evidence that either lowers
  the odds of diabetes; see section 3.6 of the report.
- **Questionnaire and preparation differences between years**, especially
  2021, may account for part of any change over time.
- **Known figure issues.** The figures were not regenerated for this
  repository. In `fig-test-performance-1.png` one value label overlaps a
  line, in `fig-stability-summary-1.png` the label 1.17 touches the limit
  line, and the BMI axes do not show the unit (kg/m²).

## Next steps

1. Rebuild all five years from the original CDC files, with survey weights,
   multiple imputation and further predictors such as race and ethnicity.
2. Test change over time formally with year-by-predictor interaction terms.
3. Score the 2015 model, unchanged, on the later surveys.
4. Check the BMI finding in a survey with measured height, weight and blood
   glucose, such as NHANES.

## Data sources and credit

- Van Thieu. *Diabetes Health Indicators (BRFSS 2015-2023)*, Version 1.
  Kaggle.
  <https://www.kaggle.com/datasets/vanthieu/diabetes-health-indicators-brfss-2015-2023>.
  License as stated on the dataset page on December 19, 2026: CC0: Public
  Domain. The dataset's author credits the cleaning protocols of Alex Teboul
  (BRFSS 2015), julnazz (BRFSS 2021) and siamaktahmasbi (BRFSS 2023).
- Centers for Disease Control and Prevention (CDC). *Behavioral Risk Factor
  Surveillance System Survey Data.* Atlanta, Georgia: U.S. Department of
  Health and Human Services, Centers for Disease Control and Prevention,
  2015, 2017, 2019, 2021, 2023.
  <https://www.cdc.gov/brfss/annual_data/annual_data.htm>.

The findings and conclusions here are those of the author and do not
represent the views of the CDC or of the dataset's author.

## License

The code in this repository is released under the MIT License; see
[`LICENSE`](LICENSE). The license covers the code only, not the survey data.
