# Results summary: delayed story recall, hormones, sleep and anxiety in perimenopause

Written by `notebooks/08_results_summary.ipynb` on 2026-12-16 from the aggregate tables in `results/tables/` (made by notebooks 05 to 07). Every number below is read from those tables. Counts of 1 to 9 women are shown as `<10`. Paths are relative to `final_project/`.

Abbreviations: SWAN, Study of Women's Health Across the Nation; EBMT, East Boston Memory Test; E2, estradiol; FSH, follicle-stimulating hormone; HT, hormone therapy; CES-D, Center for Epidemiologic Studies Depression scale; VMS, vasomotor symptoms; SD, standard deviation; CI, confidence interval; OR, odds ratio.

## 1. Question and hypothesis

**Research question:** Among women in perimenopause, are hormone levels, sleep trouble, and anxiety linked to how well they remember a short story after a delay?

**Hypothesis:** During perimenopause, women will recall fewer details after a delay at visits when they report more trouble sleeping or more anxiety. We also expect lower estradiol and higher FSH to be linked to lower recall scores.

**Outcome:** EBMT delayed story recall, ideas recalled out of 12 (`TOTIDE2`), measured at SWAN visits 4 and 6 to 10.

## 2. Sample

The main sample has **3,113 perimenopausal visits from 1,417 women**. 793 women have 2 or more perimenopausal visits; only they show change within the same woman. Each rule and the visits it removed (`results/tables/peri_sample_flow.csv`):

| step | rule | woman_visits | women | visits_removed |
|---|---|---|---|---|
| 1 | Visits with a delayed recall score | 10425 | 2665 |  |
| 2 | ... early or late perimenopause at the visit | 3733 | 1658 | 6692 |
| 3 | ... no HT use since the last visit | 3733 | 1658 | 0 |
| 4 | ... woman never had surgical menopause | 3619 | 1588 | 114 |
| 5 | ... estradiol and FSH present | 3275 | 1481 | 344 |
| 6 | ... sleep difficulty and anxiety present | 3183 | 1451 | 92 |
| 7 | ... all covariates and confounders present (main sample) | 3113 | 1417 | 70 |

Characteristics at each woman's first visit in the main sample (`peri_table1.csv`):

| characteristic | value |
|---|---|
| Women | 1417 |
| Age at the visit, years | 49.8 (2.5) |
| BMI, kg/m2 | 28.9 (7.4) |
| Estradiol, pg/mL | 36.1 [21.6, 96.3] |
| FSH, mIU/mL | 25.9 [13.1, 65.4] |
| Sleep difficulty score (1 to 5) | 2.21 (1.06) |
| Anxiety score (4 to 20) | 6.2 (2.3) |
| CES-D total (0 to 60) | 8.5 (8.4) |
| EBMT immediate recall (0 to 12) | 10.14 (1.82) |
| EBMT delayed recall (0 to 12) | 10.00 (1.87) |
| Race/ethnicity |  |
|   Black/African American | 371 (26.2%) |
|   Chinese/Chinese American | 142 (10.0%) |
|   Japanese/Japanese American | 164 (11.6%) |
|   Caucasian/White Non-Hispanic | 679 (47.9%) |
|   Hispanic | 61 (4.3%) |
| Education (at entry) |  |
|   Less than high school | 63 (4.4%) |
|   High school graduate | 222 (15.7%) |
|   Some college/technical school | 434 (30.6%) |
|   College graduate | 329 (23.2%) |
|   Post graduate education | 369 (26.0%) |
| Paying for basics (at entry) |  |
|   Very hard | 106 (7.5%) |
|   Somewhat hard | 413 (29.1%) |
|   Not very hard at all | 898 (63.4%) |
| Language of cognitive testing |  |
|   English | 1267 (89.4%) |
|   Spanish | 52 (3.7%) |
|   Cantonese | 38 (2.7%) |
|   Japanese | 60 (4.2%) |
| Smoked regularly since last visit |  |
|   No | 1221 (86.2%) |
|   Yes | 196 (13.8%) |
| Menopause stage |  |
|   Early peri | 1123 (79.3%) |
|   Late peri | 294 (20.7%) |
| Hot flashes or night sweats, past 2 weeks |  |
|   none | 669 (47.2%) |
|   1-5 days | 484 (34.2%) |
|   6+ days | 264 (18.6%) |

How much each measure varies between women and within women (`peri_predictor_spread.csv`):

| variable | visits | mean | sd_all_visits | sd_between_women | sd_within_women |
|---|---|---|---|---|---|
| Estradiol (log pg/mL) | 3113 | 3.727 | 1.006 | 0.84 | 0.777 |
| FSH (log mIU/mL) | 3113 | 3.479 | 0.992 | 0.837 | 0.725 |
| Sleep difficulty (1-5) | 3113 | 2.218 | 1.053 | 0.997 | 0.535 |
| Anxiety (4-20) | 3113 | 6.249 | 2.303 | 2.22 | 1.145 |
| EBMT delayed recall (0-12) | 3113 | 10.128 | 1.816 | 1.627 | 1.194 |

Log estradiol and log FSH are correlated (r = -0.61); sleep difficulty, anxiety and CES-D are also correlated with each other (`peri_correlations.csv`).

## 3. Methods in brief

- Linear mixed model for delayed recall, one random intercept per woman. The plan's rule was to add a random slope for time unless that fit failed or hit the boundary. Result of the rule: **random intercept only** (slope fit: "The MLE may be on the boundary of the parameter space."; `model_random_effects.csv`).
- Each predictor (log E2, log FSH, sleep difficulty, anxiety) is split into two parts: **change from her usual level** (the visit value minus her own average) and **her usual level** (her average minus the average of all women). The first answers "at visits when"; the second answers "women who usually". In the tables they are labeled "within woman" and "between women".
- Adjusted for years since the first test, practice (first-test indicator and testing occasion), age at the first test, race/ethnicity, education, financial strain at entry, BMI, smoking, testing language; the main model also adjusts for CES-D and VMS.
- Decision rule (analysis plan, section 15): a hypothesis part is **supported** when its 95% CI excludes 0 in the expected direction. The rule was written after one trial fit of the main model had been run to check the sample size and convergence; that fit's estimates were seen (section 15 of the plan says so).

## 4. Main results

### 4.1 Model sequence (`model_sequence.csv`)

| model | fixed_terms | aic | marginal_r2 | conditional_r2 | lr_chi2_vs_previous | df | p_vs_previous |
|---|---|---|---|---|---|---|---|
| M1 time and practice | 4 | 12233.5 | 0.008 | 0.365 |  |  |  |
| M2 + covariates | 20 | 11944.6 | 0.134 | 0.377 | 320.94 | 16.0 | <0.001 |
| M3 + predictors | 28 | 11952.8 | 0.136 | 0.377 | 7.726 | 8.0 | 0.461 |
| M4 + confounders (main) | 31 | 11954.6 | 0.136 | 0.379 | 4.186 | 3.0 | 0.242 |

Adding the four predictors (8 terms) to the time, practice and covariate model: likelihood-ratio chi-square 7.73 on 8 df, p = 0.461. Together they **do not** improve the fit at the 5% level. Intraclass correlation of model 1 (time and practice only): 0.36 (the share of variance that lies between women).

### 4.2 Hypothesis tests (main model, `model_hypotheses.csv`)

| hypothesis | predictor | part | expected_sign | effect per 1 SD (ideas) | 95% CI | p | q (BH) | verdict |
|---|---|---|---|---|---|---|---|---|
| H1a | Sleep difficulty | within woman | - | -0.02 | -0.07 to 0.04 | 0.524 | 0.618 | Not supported (95% CI includes 0) |
| H1b | Anxiety | within woman | - | 0.02 | -0.04 to 0.07 | 0.498 | 0.618 | Not supported (95% CI includes 0) |
| H2a | Estradiol (log) | within woman | + | -0.03 | -0.10 to 0.04 | 0.390 | 0.618 | Not supported (95% CI includes 0) |
| H2a | Estradiol (log) | between women | + | 0.05 | -0.05 to 0.15 | 0.290 | 0.618 | Not supported (95% CI includes 0) |
| H2b | FSH (log) | within woman | - | -0.03 | -0.11 to 0.06 | 0.541 | 0.618 | Not supported (95% CI includes 0) |
| H2b | FSH (log) | between women | - | 0.07 | -0.03 to 0.17 | 0.167 | 0.618 | Not supported (95% CI includes 0) |
| secondary | Sleep difficulty | between women | - | -0.02 | -0.10 to 0.07 | 0.702 | 0.702 | Not supported (95% CI includes 0) |
| secondary | Anxiety | between women | - | -0.07 | -0.16 to 0.03 | 0.181 | 0.618 | Not supported (95% CI includes 0) |

In words (main model; 1 SD of each part is given in brackets):

- At visits when a woman's sleep difficulty was 1 SD (0.48 points on the 1-5 score) above her own usual level, delayed recall differed by -0.02 ideas (95% CI -0.07 to 0.04).
- At visits when a woman's anxiety was 1 SD (1.02 points on the 4-20 score) above her own usual level, delayed recall differed by +0.02 ideas (95% CI -0.04 to 0.07).
- At visits when a woman's estradiol was 1 SD (0.69 log units, about 2.0-fold) above her own usual level, delayed recall differed by -0.03 ideas (95% CI -0.10 to 0.04).
- At visits when a woman's FSH was 1 SD (0.65 log units, about 1.9-fold) above her own usual level, delayed recall differed by -0.03 ideas (95% CI -0.11 to 0.06).
- Women whose usual estradiol was 1 SD higher than other women's recalled +0.05 ideas (95% CI -0.05 to 0.15).
- Women whose usual FSH was 1 SD higher than other women's recalled +0.07 ideas (95% CI -0.03 to 0.17).
- Women whose usual sleep difficulty was 1 SD higher than other women's recalled -0.02 ideas (95% CI -0.10 to 0.07).
- Women whose usual anxiety was 1 SD higher than other women's recalled -0.07 ideas (95% CI -0.16 to 0.03).

Per doubling of the hormone level (`coef_per_doubling` in `model_main_effects.csv`): Estradiol (log) within woman -0.031 ideas; Estradiol (log) between women +0.044 ideas; FSH (log) within woman -0.028 ideas; FSH (log) between women +0.058 ideas.

Other terms in the main model whose 95% CI excludes 0 (`model_main_all_terms.csv`; these are adjustment terms, not part of the hypothesis):

| term | coef | ci_low | ci_high | p |
|---|---|---|---|---|
| C(RACE, Treatment(4))[T.1] | -0.773 | -0.959 | -0.586 | 0.0 |
| C(RACE, Treatment(4))[T.2] | -0.601 | -0.892 | -0.31 | 0.0 |
| C(DEGREE_SCR, Treatment(3))[T.1.0] | -1.296 | -1.731 | -0.861 | 0.0 |
| C(DEGREE_SCR, Treatment(3))[T.4.0] | 0.26 | 0.058 | 0.462 | 0.012 |
| C(DEGREE_SCR, Treatment(3))[T.5.0] | 0.438 | 0.235 | 0.64 | 0.0 |
| C(LANGCOG)[T.2.0] | -1.439 | -2.381 | -0.497 | 0.003 |
| YEARS_SINCE_COG1 | -0.182 | -0.358 | -0.006 | 0.042 |
| COG_OCCASION | 0.332 | 0.108 | 0.556 | 0.004 |
| BMI_C | 0.016 | 0.005 | 0.027 | 0.006 |

### 4.3 Planned interactions (`model_interactions.csv`)

| interaction | coef_per_sd_x_sd | ci_low | ci_high | p | q_bh |
|---|---|---|---|---|---|
| Estradiol (log) x Sleep difficulty (within woman) | 0.014 | -0.035 | 0.063 | 0.582 | 0.727 |
| FSH (log) x Sleep difficulty (within woman) | -0.026 | -0.076 | 0.024 | 0.313 | 0.727 |
| Estradiol (log) x Anxiety (within woman) | 0.019 | -0.034 | 0.072 | 0.476 | 0.727 |
| FSH (log) x Anxiety (within woman) | 0.0 | -0.052 | 0.052 | 0.999 | 0.999 |
| Sleep difficulty x Anxiety (within woman) | 0.04 | -0.005 | 0.086 | 0.082 | 0.408 |

0 of 5 interactions have a Benjamini-Hochberg q below 0.05.

## 5. Model checks

- Collinearity: the largest VIF among the 8 predictor terms is 2.51 (LOG_FSH_W). The time terms have the largest VIFs overall (YEARS_SINCE_COG1 30.9, COG_OCCASION 23.8), because years since the first test and the testing occasion rise together; they are adjustment terms (`model_vif.csv`).
- Ceiling: 31.4% of main-sample visits score 12 of 12. The conditional residuals are skewed (skewness -0.76). Mean marginal residuals by prediction group lie between -0.12 and 0.23 ideas (`model_residuals_by_fitted_group.csv`). The binomial model in section 6 is the check against the ceiling.

## 6. Sensitivity analyses (`sens_agreement.csv`, `sens_linear_models.csv`, `sens_binomial.csv`)

Number of analyses (S0 main model to S13) in which each term's 95% CI excludes 0 in the expected direction, in the opposite direction, or includes 0:

| term | Supported | Opposite direction | Not supported (95% CI includes 0) | analyses |
|---|---|---|---|---|
| Anxiety, between women | 1 | 0 | 13 | 14 |
| Anxiety, within woman | 0 | 0 | 14 | 14 |
| Estradiol (log), between women | 1 | 0 | 12 | 13 |
| Estradiol (log), within woman | 0 | 0 | 13 | 13 |
| FSH (log), between women | 0 | 0 | 13 | 13 |
| FSH (log), within woman | 0 | 0 | 13 | 13 |
| Sleep difficulty, between women | 0 | 0 | 14 | 14 |
| Sleep difficulty, within woman | 0 | 0 | 14 | 14 |

Analyses in which a term's CI excluded 0:

| analysis | predictor | part | coef_per_sd | ci_low_per_sd | ci_high_per_sd | verdict |
|---|---|---|---|---|---|---|
| S11 Adjusted for immediate recall | Estradiol (log) | between women | 0.06 | 0.0 | 0.119 | Supported |
| S12 Immediate recall as outcome | Anxiety | between women | -0.096 | -0.187 | -0.004 | Supported |

S11 and S12 answer different questions from the main model: S11 adjusts delayed recall for immediate recall (how much of the story is kept over the delay), and S12 has immediate recall as its outcome. No p-values in the sensitivity analyses are adjusted for multiple testing.

Binomial model (S14, ideas recalled out of 12, odds ratios per 1 SD; above 1 = more ideas recalled):

| predictor | part | OR per 1 SD | 95% CI | verdict |
|---|---|---|---|---|
| Estradiol (log) | within woman | 0.979 | 0.935 to 1.025 | Not supported (95% CI of the OR includes 1) |
| Estradiol (log) | between women | 1.017 | 0.954 to 1.085 | Not supported (95% CI of the OR includes 1) |
| FSH (log) | within woman | 0.982 | 0.931 to 1.037 | Not supported (95% CI of the OR includes 1) |
| FSH (log) | between women | 1.039 | 0.972 to 1.110 | Not supported (95% CI of the OR includes 1) |
| Sleep difficulty | within woman | 0.990 | 0.957 to 1.024 | Not supported (95% CI of the OR includes 1) |
| Sleep difficulty | between women | 0.997 | 0.943 to 1.054 | Not supported (95% CI of the OR includes 1) |
| Anxiety | within woman | 1.014 | 0.980 to 1.048 | Not supported (95% CI of the OR includes 1) |
| Anxiety | between women | 0.966 | 0.908 to 1.028 | Not supported (95% CI of the OR includes 1) |

Exploratory (unadjusted p-values): do the links differ by stage? Joint Wald tests of the 4 product terms (`sens_exploratory_stage.csv`):

| analysis | joint_wald_chi2 | joint_df | joint_p | n_visits | n_women |
|---|---|---|---|---|---|
| E1 late vs early peri | 1.059 | 4 | 0.901 | 3113 | 1417 |
| E2 peri vs pre and post | 2.674 | 4 | 0.614 | 7248 | 2161 |

## 7. Answer to the research question

**In these SWAN data, none of the 6 primary hypothesis tests is supported.** Among 1,417 perimenopausal women (3,113 visits), delayed story recall was not detectably lower at visits with more sleep trouble or more anxiety than usual, and was not detectably linked to estradiol or FSH, either as change from her usual level or as her usual level.

The estimates are precise enough to rule out large effects of change from her usual level: every such 95% CI in the main model lies within ±0.11 ideas (out of 12) per 1 SD change. Effects smaller than that cannot be ruled out. For scale, the SD of delayed recall across visits is 1.82 ideas and its SD within women is 1.19 ideas (`peri_predictor_spread.csv`).

No term for change from her usual level has a 95% CI excluding 0 in any of the 11 sensitivity analyses of delayed recall (S1 to S10, S13), and none in the binomial model (S14), so this conclusion does not depend on those analysis choices.

This is an observational study: the links, or their absence, do not show cause and effect.

## 8. Limitations taken from the data and documentation

- Ceiling: 31.4% of visits score the maximum of 12, which limits how much higher recall can be seen.
- Change within the same woman: only 793 of 1,417 women have 2 or more perimenopausal visits.
- Missing values: 506 eligible visits were left out because a model value was missing; the most common missing value was estradiol (344 visits; `peri_missing_reasons.csv`). Their mean delayed recall was 9.80 vs 10.13 in included visits (standardized difference 0.17).
- Study site is not in the public-use files, so it is not adjusted for (`docs/variable_map.csv`).
- Hormone results below the detection limit: how they were stored in the ICPSR files is unknown, and assay periods cannot be dated (`docs/qc_report.md`, section 3). Adding visit number as a category (S7) is only a rough substitute.
- Visit 9 tested only women not tested at visit 8 (`docs/qc_report.md`, section 2).

## 9. Assumed rather than confirmed

- The sleep difficulty score (mean of 3 items), the anxiety score (sum of 4 items) and the CES-D scoring were chosen by this project; they are not SWAN definitions.
- Hormone values below the detection limit are treated as measured values.
- The 90-day window between the hormone draw and the test (S5) and the decision rule for "supported" were set by this project.
- The data, documentation and software used are cited in `docs/references.md`. Published studies for the expected directions are still marked `[REF NEEDED]` in `docs/analysis_plan.md`; `docs/references.md` (section 5) lists candidate SWAN publications on memory and cognition for the team to read.
