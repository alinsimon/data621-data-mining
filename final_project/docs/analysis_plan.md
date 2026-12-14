# Analysis plan: hormones, sleep, anxiety and memory across the menopausal transition

Written on 2026-12-13, before any model was fitted. All paths are relative to `final_project/`. Variable names are those in `docs/variable_map.csv` and `data/derived/swan_long.parquet`. Quality-control results are in `docs/qc_report.md`.

Abbreviations: SWAN, Study of Women's Health Across the Nation; EBMT, East Boston Memory Test; SDMT, Symbol Digit Modalities Test; E2, estradiol; FSH, follicle-stimulating hormone; HT, hormone therapy; CES-D, Center for Epidemiologic Studies Depression scale; VMS, vasomotor symptoms; BSO, bilateral salpingo-oophorectomy; LLD, lower limit of detection; FDR, false discovery rate; BLUP, best linear unbiased predictor; MAR, missing at random.

## 1. Research question and hypothesis

**Research question:** What factors are linked to more trouble with memory during perimenopause?

**Hypothesis:** We expect lower memory test scores to go with lower estradiol (E2), higher FSH, more trouble sleeping, and more anxiety. We also expect the link between hormone levels and memory scores to be stronger when women report more trouble sleeping or more anxiety.

We measure memory by how much of a short story women remember right away and after a delay. We look at changes for each woman as well as differences between women. By comparing stages before, during, and after the menopause transition, we can check whether the links are stronger during perimenopause. These comparisons do not establish cause and effect.

## 2. Analytic sample

- Unit of analysis: a woman-visit with at least one cognitive score (`COG_TESTED = 1`). Cognitive scores exist at visits 4 and 6 to 10.
- Women: all women with at least one such visit. `results/tables/qc_analytic_sample.csv` gives 2,666 women and 10,439 woman-visits before exclusions.
- Menopause stage at each cognitive visit, from `STATUS` (`visit06_Codebook-PI.pdf` p94):
  - pre: `STATUS = 5`;
  - early peri: `STATUS = 4`;
  - late peri: `STATUS = 3`;
  - post (natural): `STATUS = 2`.
- Visits left out of the main models:
  - `STATUS = 7` (unknown due to HT use);
  - `STATUS = 6` (pregnant or breastfeeding);
  - visits with `HT_SINCE_LAST = 1` (HT use since the last visit).
- Women with surgical menopause (`STATUS` 1 or 8 at any visit) are left out of the main models. Their visits before surgery are also left out, because their stage at those visits is not comparable after the surgery. They are described separately and added back in a sensitivity analysis.
- Hormone values are set to missing at visits where the E2 duplicate-assay flag is set (`E2_QC_FLAG = 1`). The documentation says such data should be left out or used with caution (`visit10_Codebook-PI.pdf` p89).

## 3. Outcomes

- Primary (memory): EBMT immediate recall total (`TOTIDE1`) and EBMT delayed recall total (`TOTIDE2`).
- Secondary: SDMT items correct (`SDMTCOR`) and Digits Backward total (`DIGTOT`).
- The Faces test (`FACEIMD`, `FACEDLY`) was given only at visits 7 to 9, so it is not modelled.
- Each test is converted to a z-score. The mean and standard deviation come from the sample's first assessment (`COG_OCCASION = 1`, after exclusions). The same mean and standard deviation are applied at every visit, so change over time is kept.
- `qc_cog_score_summary.csv` shows that EBMT medians are 10 to 11 out of 12. A ceiling effect is likely. Residual plots will be checked. If the residuals are strongly skewed, a sensitivity model will treat EBMT as an ordinal outcome.
- Data handling:
  - SDMT scores with `SDMT_NOT_PROTOCOL = 1` are set to missing.
  - The visit 4 Digits Backward totals that coexist with a not-administered code (`DIG_ITEM_SPECIAL = 1`) are set to missing.
  - The visit 7 records with SDMT correct greater than attempted are kept; the study confirmed them (`visit07_Codebook-PI.pdf` p7).

## 4. Predictors

All are time-varying, measured at the same visit as the cognitive test.

| Predictor | Variable | Form |
|---|---|---|
| E2 | `E2AVE` | natural log |
| FSH | `FSH` | natural log |
| Sleep difficulty | mean of `TRBLSLE`, `WAKEUP`, `WAKEARL` (each 1 = not in the past 2 weeks to 5 = 5 or more times a week) | requires all 3 items; [REF NEEDED: sleep difficulty score from SWAN symptom items] |
| Anxiety | `ANX4_SUM` (sum of `IRRITAB`, `NRVOUS`, `HARTRAC`, `FEARFULA`; range 4 to 20) | provisional; [REF NEEDED: SWAN anxiety symptom score] |

- Each predictor is split into two parts:
  - a between-woman part: her mean over her analysed visits;
  - a within-woman part: the visit value minus her mean.
- Both parts enter every model. Each is standardised (divided by its sample standard deviation) so that effects are comparable.
- The hormone draw and the cognitive test are separate dated events (`HRMDAY`, `COGDAY`, both in days since baseline). The analysis code will report the gap between them. Visits with a gap over 90 days will be dropped in a sensitivity analysis.
- Overall sleep quality (`SLEEPQL`, visits 3 to 10) replaces the sleep difficulty score in a sensitivity analysis.

## 5. Confounders and covariates

- Confounders, both time-varying:
  - depressive symptoms: `CESD_TOTAL` (provisional; [REF NEEDED: CES-D scoring]);
  - VMS: the larger of `HOTFLAS` and `NITESWE`, grouped as none (1), 1 to 5 days (2), 6 or more days (3 to 5) in the past 2 weeks.
- CES-D overlap: the CES-D includes restless sleep (`RESTLES`) and feeling fearful (`FEARFUL`), which overlap with the sleep and anxiety predictors. A version of `CESD_TOTAL` without these two items is used as a sensitivity check.
- Every main model is also fitted without CES-D and VMS, as the brief asks.
- Time and practice effects:
  - time: years since the first cognitive assessment (`YEARS_SINCE_COG1`);
  - practice: testing occasion (`COG_OCCASION`) and an indicator for the first test (`COG_OCCASION = 1`).
  - Time and occasion are strongly related. Occasion enters as the first-test indicator plus a linear term. If the model does not converge or the estimates are unstable, only the first-test indicator is kept.
- Other covariates:
  - age at first cognitive assessment;
  - race/ethnicity (`RACE`, 5 groups);
  - education (`DEGREE_SCR`, 5 groups);
  - financial strain at entry (`HOW_HARD_SCR`);
  - BMI (`BMI`, time-varying);
  - smoking since the last visit (`SMOKERE`, time-varying);
  - language of testing (`LANGCOG`). Language was not in the brief's list; it is added because tests were given in 4 languages. You may remove it.
- Study site is not in the public-use files (`docs/variable_map.csv`), so it cannot be adjusted for. This is listed as a limitation. Any overlap between site and race/ethnicity cannot be checked in these files.

## 6. Main models

- Linear mixed models, one per outcome, fitted with `statsmodels` `MixedLM`:
  - random intercept and random slope for time, by woman, with unstructured covariance;
  - fixed effects: time, the practice terms, the between- and within-woman parts of all four predictors, the confounders and the covariates;
  - estimation by restricted maximum likelihood for the reported estimates, and by maximum likelihood for likelihood-ratio tests between nested models.
- Model sequence for each outcome:
  1. time and practice only;
  2. plus covariates;
  3. plus the four predictors (main effects);
  4. plus confounders (the main model);
  5. the main model without confounders (sensitivity).
- Reported: coefficients with 95% confidence intervals and p-values.
- Convergence warnings, singular random-effect covariance and residual patterns are checked and reported for every model. If the random slope does not converge, the model is refitted with a random intercept only, and this is reported.

## 7. Interactions (the core question)

- Interactions use the within-woman parts: the question is whether changes in one factor alter the link between changes in another and memory.
- Between-woman interactions are fitted as a secondary analysis.
- Planned two-way interactions, each added one at a time to the main model:
  - log E2 × sleep difficulty;
  - log FSH × sleep difficulty;
  - log E2 × anxiety;
  - log FSH × anxiety;
  - sleep difficulty × anxiety;
  - each of the four predictors × menopause stage (4 tests; each is a joint 3-degree-of-freedom Wald test).
- That is 9 tests per outcome. For the 2 primary outcomes this gives 18 tests, which form one Benjamini-Hochberg FDR family. The secondary outcomes (SDMT, Digits Backward) form a second family of 18 tests.
- Three-way interactions (for example log E2 × sleep difficulty × stage) are exploratory only. They are reported without FDR control and labelled exploratory.

## 8. Lagged models

- Predictors and confounders at the previous annual visit predict cognition at the current visit. Example: visit 5 values predict visit 6 scores.
- Hormones, sleep and anxiety items exist at every visit from 0 to 10 (`docs/variable_map.csv`), so every cognitive visit has a previous visit.
- The main and interaction models are refitted with lagged predictors, adjusting for the outcome at the previous cognitive visit where one exists.
- We report whether the results are similar when we use measurements from the previous visit instead of the same visit. A link with an earlier measurement does not show that it caused the change in memory.

## 9. Who has the most trouble with memory over time?

- Change in memory: we estimate how each woman's ability to recall the story after a delay changes over time, allowing for practice from taking the test more than once. We use her BLUP random slope from the EBMT delayed recall model with time and practice terms only (model 1), among women tested at least 3 times.
- Most affected group: the fifth of women whose estimated scores fell the most or improved the least. We chose the cut-off before seeing the results.
- Logistic regression predicts membership of the most affected group from:
  - baseline (visit 0) log E2, log FSH, sleep difficulty, anxiety, CES-D, VMS;
  - race/ethnicity, education, financial strain at entry and BMI;
  - transition characteristics: menopause stage at the first cognitive visit; whether she was in late peri or post stage by the last cognitive visit; her change in log FSH from the first to the last cognitive visit.
- BLUPs are shrunk toward the mean. As a check, the analysis is repeated with each woman's ordinary least-squares slope.
- The brief's second definition, the shortfall in the practice gain seen in premenopause, is also computed. It is the woman's change between her first two occasions minus the mean change among women who stayed premenopausal at both. It is analysed the same way.
- Latent class trajectory models: R 4.4.2 is installed, but the R package `lcmm` is not. This step is skipped unless you approve installing `lcmm` from CRAN.

## 10. Missing data and dropout

- Described for each analysis variable: the number of women and visits with missing values (`docs/qc_report.md`, section 5, gives the first counts).
- Visit 8 has more missing data than the visits around it, and visit 9 testing covered only women not tested at visit 8. Both patterns are described. Neither can be explained from the documentation read so far.
- Completers are compared with dropouts. Completers have a cognitive score at visit 10; dropouts were tested at visit 4 or 6 but have no visit 10 score. The comparison uses their baseline characteristics and their first cognitive scores (means, proportions and standardised differences).
- Mixed models fitted by likelihood give unbiased estimates if missingness depends only on observed data (MAR). This assumption cannot be tested. The completer–dropout comparison shows how plausible it is.

## 11. Sensitivity analyses

1. Women who ever reported HT use (`HT_SINCE_LAST = 1` or `STATUS = 7` at any visit) removed entirely, not only the affected visits.
2. Women with surgical menopause added back, with a surgical-menopause indicator. This is the reverse of the main exclusion; the brief asks to exclude them, and the main models already do.
3. Assay changes: the detection limits changed by calendar date (`visit10_Codebook-PI.pdf` p90). Draw dates are given only as days since baseline (`visit07_Codebook-PI.pdf` p7), so assay periods cannot be assigned. As an approximation, models add visit number as a categorical term. This is not a true adjustment for assay changes.
4. Complete cases: woman-visits with every model variable present, no imputation.
5. Main models without CES-D and VMS (section 5).
6. CES-D without the restless sleep and fearful items (section 5).
7. Sleep quality (`SLEEPQL`) in place of the sleep difficulty score.
8. Hormone draw and cognitive test more than 90 days apart removed.

Values below the LLD cannot be handled. Their coding in the ICPSR files is unknown (`docs/qc_report.md`, section 3). This is stated as a limitation.

## 12. Expected direction of main effects (stated before results)

These expectations are written before any model is fitted. Each one needs a citation before the results are written up.

- Higher E2 (within and between woman): better memory. [REF NEEDED: estradiol and verbal memory in midlife women]
- Higher FSH: worse memory. [REF NEEDED: FSH and cognition across the menopausal transition]
- More sleep difficulty: worse memory. [REF NEEDED: sleep disturbance and memory in midlife women]
- More anxiety: worse memory. [REF NEEDED: anxiety symptoms and cognitive performance in perimenopause]
- Practice: higher scores at later occasions, with the largest gain between the first and second test.
- Stage: smaller practice gains in late peri than in pre. [REF NEEDED: practice effects by menopause stage]
- Interactions:
  - the negative association of low E2 or high FSH with memory is stronger when sleep difficulty or anxiety is higher;
  - sleep difficulty and anxiety together are worse than either alone;
  - the associations are stronger in early and late peri than in pre or post.

## 13. Outputs

- Code: `analysis/`, one script per model family, each runnable from start to finish (Table 1, main effects, interactions, lagged, susceptibility, sensitivity).
- Tables: CSV and markdown in `results/tables/`.
- Figures: `results/figures/`:
  - memory trajectories by stage;
  - predicted memory scores across levels of E2 × sleep difficulty and E2 × anxiety, with 95% confidence bands.
- Every shared table and figure shows aggregate results only, with cells under 10 women suppressed.

## 14. Assumed rather than confirmed

- The sleep difficulty score, the anxiety score (`ANX4_SUM`) and the CES-D scoring are choices made by this project, not SWAN definitions.
- Using visit number as a proxy for assay period is an approximation (section 11).
- The 20% cut-off for the most affected group and the 3-occasion minimum for slopes are choices made by this project.
- Adding language of testing as a covariate is a choice made by this project.
- The analysis treats E2 values in the files as measured values. How below-LLD results were stored is unknown.
