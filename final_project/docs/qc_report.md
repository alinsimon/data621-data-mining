# Quality-control report: SWAN long file

Written by step 9 of `notebooks/03_data_preparation.ipynb` on 2026-12-16 from `data/derived/swan_long.parquet` (made in step 8 of the same notebook). Every number below is read from a table saved in `results/tables/qc_*.csv`. Counts of 1 to 9 women, and statistics based on fewer than 10 women, are shown as `<10`.

Abbreviations: QC, quality control; SWAN, Study of Women's Health Across the Nation; EBMT, East Boston Memory Test; SDMT, Symbol Digit Modalities Test; E2, estradiol; FSH, follicle-stimulating hormone; T, testosterone; SHBG, sex hormone-binding globulin; DHEAS, dehydroepiandrosterone sulfate; LLD, lower limit of detection; BSO, bilateral salpingo-oophorectomy; HT, hormone therapy; CES-D, Center for Epidemiologic Studies Depression scale; CV, coefficient of variation.

## 1. File

The long file has 28789 rows (one per woman per visit attended), 3302 women and 128 columns.

| visits_attended | women |
|---|---|
| 1 | 207 |
| 2 | 133 |
| 3 | 84 |
| 4 | 69 |
| 5 | 60 |
| 6 | 173 |
| 7 | 178 |
| 8 | 198 |
| 9 | 144 |
| 10 | 292 |
| 11 | 1764 |

## 2. Cognitive testing

The files hold cognitive test scores at visits 4 and 6 to 10. The testing occasion number (`COG_OCCASION`) counts a woman's visits with any of the EBMT immediate or delayed total, SDMT correct or Digits Backward total.

| visit | attended | tested | pct_tested | n_TOTIDE1 | n_TOTIDE2 | n_SDMTCOR | n_DIGTOT |
|---|---|---|---|---|---|---|---|
| 4 | 2679 | 2425 | 90.5 | 2419 | 2416 | 2416 | 2397 |
| 6 | 2448 | 2105 | 86.0 | 2105 | 2105 | 2095 | 2058 |
| 7 | 2413 | 2053 | 85.1 | 2052 | 2051 | 2043 | 1998 |
| 8 | 2278 | 1413 | 62.0 | 1412 | 1410 | 1410 | 1382 |
| 9 | 2469 | 552 | 22.4 | 552 | 552 | 544 | 539 |
| 10 | 2245 | 1891 | 84.2 | 1891 | 1891 | 1882 | 1830 |

| VISIT | occasion_1 | occasion_2 | occasion_3 | occasion_4 | occasion_5 |
|---|---|---|---|---|---|
| 4 | 2425 | 0 | 0 | 0 | 0 |
| 6 | 133 | 1972 | 0 | 0 | 0 |
| 7 | 57 | 214 | 1782 | 0 | 0 |
| 8 | 23 | 62 | 155 | 1173 | 0 |
| 9 | 13 | 29 | 58 | 452 | 0 |
| 10 | 15 | 34 | 88 | 249 | 1505 |

Women by number of testing occasions (0 = never tested): 0: 636; 1: 355; 2: 228; 3: 209; 4: 369; 5: 1505.

Visit 9 testing and visit 8 testing do not overlap: 0 women were tested at both, 552 at visit 9 only. No woman can therefore have more than 5 occasions. The documentation read so far does not explain this pattern.

| score | visit | n | mean | sd | p25 | median | p75 |
|---|---|---|---|---|---|---|---|
| TOTIDE1 | 4 | 2419 | 10.02 | 1.83 | 9.0 | 10.0 | 12.0 |
| TOTIDE1 | 6 | 2105 | 10.21 | 1.81 | 9.0 | 10.0 | 12.0 |
| TOTIDE1 | 7 | 2052 | 10.32 | 1.71 | 9.0 | 11.0 | 12.0 |
| TOTIDE1 | 8 | 1412 | 10.52 | 1.59 | 10.0 | 11.0 | 12.0 |
| TOTIDE1 | 9 | 552 | 10.16 | 1.78 | 9.0 | 10.0 | 12.0 |
| TOTIDE1 | 10 | 1891 | 10.34 | 1.72 | 10.0 | 11.0 | 12.0 |
| TOTIDE2 | 4 | 2416 | 9.84 | 1.89 | 9.0 | 10.0 | 11.0 |
| TOTIDE2 | 6 | 2105 | 10.02 | 1.9 | 9.0 | 10.0 | 12.0 |
| TOTIDE2 | 7 | 2051 | 10.15 | 1.78 | 9.0 | 10.0 | 12.0 |
| TOTIDE2 | 8 | 1410 | 10.36 | 1.64 | 9.25 | 11.0 | 12.0 |
| TOTIDE2 | 9 | 552 | 9.97 | 1.84 | 9.0 | 10.0 | 12.0 |
| TOTIDE2 | 10 | 1891 | 10.22 | 1.75 | 9.0 | 10.0 | 12.0 |
| SDMTCOR | 4 | 2416 | 54.46 | 11.95 | 49.0 | 56.0 | 62.0 |
| SDMTCOR | 6 | 2095 | 56.18 | 11.4 | 50.0 | 57.0 | 64.0 |
| SDMTCOR | 7 | 2043 | 57.23 | 11.29 | 51.0 | 58.0 | 65.0 |
| SDMTCOR | 8 | 1410 | 58.66 | 11.3 | 52.0 | 59.0 | 65.0 |
| SDMTCOR | 9 | 544 | 56.16 | 11.4 | 51.0 | 57.0 | 63.0 |
| SDMTCOR | 10 | 1882 | 57.26 | 11.58 | 51.0 | 58.0 | 65.0 |
| DIGTOT | 4 | 2397 | 6.5 | 2.32 | 5.0 | 6.0 | 8.0 |
| DIGTOT | 6 | 2058 | 6.75 | 2.4 | 5.0 | 6.0 | 8.0 |
| DIGTOT | 7 | 1998 | 6.87 | 2.31 | 5.0 | 6.0 | 8.0 |
| DIGTOT | 8 | 1382 | 6.99 | 2.34 | 5.0 | 7.0 | 9.0 |
| DIGTOT | 9 | 539 | 6.63 | 2.23 | 5.0 | 6.0 | 8.0 |
| DIGTOT | 10 | 1830 | 6.8 | 2.36 | 5.0 | 6.0 | 8.0 |
| FACEIMD | 7 | 2032 | 37.74 | 4.8 | 35.0 | 38.0 | 41.0 |
| FACEIMD | 8 | 1393 | 40.89 | 4.5 | 38.0 | 42.0 | 44.0 |
| FACEIMD | 9 | 518 | 39.21 | 4.67 | 36.0 | 40.0 | 43.0 |
| FACEDLY | 7 | 2029 | 39.41 | 4.42 | 37.0 | 40.0 | 43.0 |
| FACEDLY | 8 | 1392 | 41.82 | 3.92 | 40.0 | 42.0 | 45.0 |
| FACEDLY | 9 | 516 | 40.35 | 4.7 | 38.0 | 41.0 | 44.0 |

SDMT administration status (1 = administered; 6 to 9 = not administered, by reason; 10 = administered but not per protocol):

| VISIT | SDMTSTA=1 | SDMTSTA=6 | SDMTSTA=7 | SDMTSTA=9 | SDMTSTA=10 |
|---|---|---|---|---|---|
| 4 | 2416 | <10 | <10 | <10 | 0 |
| 6 | 2089 | <10 | <10 | <10 | <10 |
| 7 | 2039 | <10 | <10 | <10 | <10 |
| 8 | 1408 | <10 | <10 | <10 | <10 |
| 9 | 544 | 0 | <10 | <10 | <10 |
| 10 | 1881 | <10 | <10 | <10 | <10 |

| visit | sdmt_not_protocol | sdmt_correct_gt_attempted | digit_item_special_code | digit_item_special_with_DIGTOT | flag_testing_outside_window |
|---|---|---|---|---|---|
| 4 | 0 | 0 | 35 | 25 | <10 |
| 6 | <10 | 0 | 53 | 0 | <10 |
| 7 | <10 | <10 | 54 | 0 | <10 |
| 8 | <10 | 0 | 31 | 0 | 0 |
| 9 | <10 | 0 | 13 | 0 | 0 |
| 10 | <10 | 0 | 61 | 0 | <10 |

`digit_item_special_with_DIGTOT` counts women who have a not-administered code in at least one Digits Backward trial item but still have a total score. `DIGTOT` equals the sum of the 0/1 trial items wherever no special code is present.

## 3. Hormones

Units: E2 pg/mL, FSH mIU/mL, T ng/dL, SHBG nM, DHEAS ug/dL (`visit10_Codebook-PI.pdf` p89).

| hormone | visit | attended | pct_missing | n | mean | sd | p25 | median | p75 | pct_below_lowest_LLD | pct_below_highest_LLD | n_equal_to_an_LLD_value |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| E2AVE | 0 | 3302 | <10 | 3293 | 76.74 | 80.42 | 33.0 | 55.15 | 88.7 | 0.0 | <10 | 0 |
| E2AVE | 1 | 2881 | 4.5 | 2752 | 74.02 | 85.19 | 28.8 | 49.0 | 85.05 | 0.0 | <10 | 0 |
| E2AVE | 2 | 2748 | 8.7 | 2509 | 71.15 | 161.74 | 23.65 | 38.4 | 78.85 | 0.0 | 0.8 | <10 |
| E2AVE | 3 | 2709 | 13.6 | 2341 | 66.71 | 81.31 | 21.8 | 36.45 | 76.9 | 0.0 | 2.6 | <10 |
| E2AVE | 4 | 2679 | 15.5 | 2265 | 67.81 | 96.22 | 19.55 | 33.95 | 73.0 | 0.0 | 2.3 | <10 |
| E2AVE | 5 | 2617 | 19.9 | 2097 | 59.5 | 119.55 | 14.9 | 28.4 | 62.8 | 0.0 | 3.6 | <10 |
| E2AVE | 6 | 2448 | 16.1 | 2054 | 49.73 | 73.22 | 13.26 | 23.12 | 50.69 | 0.0 | 4.0 | 0 |
| E2AVE | 7 | 2413 | 15.2 | 2047 | 46.13 | 79.75 | 13.95 | 21.35 | 37.67 | 0.0 | 2.6 | <10 |
| E2AVE | 8 | 2278 | 36.3 | 1450 | 45.76 | 72.17 | 14.7 | 22.4 | 39.43 | 0.0 | 1.7 | 0 |
| E2AVE | 9 | 2469 | 18.3 | 2018 | 33.76 | 51.25 | 14.85 | 20.48 | 29.6 | 0.0 | 1.4 | 0 |
| E2AVE | 10 | 2245 | 15.1 | 1907 | 28.77 | 40.33 | 13.5 | 17.75 | 25.73 | 0.0 | 0.7 | <10 |
| FSH | 0 | 3302 | 0.3 | 3292 | 24.44 | 26.49 | 10.8 | 15.9 | 26.4 | 0.0 | 0.0 | 0 |
| FSH | 1 | 2881 | 4.5 | 2752 | 32.05 | 34.99 | 11.8 | 19.05 | 36.2 | 0.0 | 0.0 | 0 |
| FSH | 2 | 2748 | 8.6 | 2511 | 41.54 | 44.81 | 13.3 | 22.3 | 52.6 | 0.0 | 0.0 | 0 |
| FSH | 3 | 2709 | 13.4 | 2346 | 46.58 | 46.4 | 14.1 | 27.45 | 63.05 | 0.0 | <10 | 0 |
| FSH | 4 | 2679 | 15.2 | 2271 | 51.59 | 46.91 | 14.95 | 34.1 | 78.05 | 0.0 | <10 | 0 |
| FSH | 5 | 2617 | 18.0 | 2145 | 54.22 | 44.38 | 17.7 | 43.5 | 81.7 | 0.0 | 0.0 | 0 |
| FSH | 6 | 2448 | 15.6 | 2066 | 63.43 | 45.84 | 23.45 | 58.1 | 93.28 | 0.0 | 0.0 | 0 |
| FSH | 7 | 2413 | 14.9 | 2054 | 75.98 | 48.61 | 36.02 | 74.95 | 105.4 | 0.0 | 0.0 | 0 |
| FSH | 8 | 2278 | 36.3 | 1450 | 85.51 | 52.95 | 44.45 | 82.5 | 117.95 | 0.0 | 0.0 | 0 |
| FSH | 9 | 2469 | 18.1 | 2022 | 95.8 | 52.25 | 61.62 | 90.8 | 122.98 | 0.0 | 0.0 | 0 |
| FSH | 10 | 2245 | 15.0 | 1909 | 110.0 | 55.5 | 73.1 | 106.0 | 141.8 | 0.0 | <10 | 0 |
| T | 0 | 3302 | 0.3 | 3291 | 46.95 | 29.04 | 29.7 | 41.5 | 56.24 | 0.0 | 0.0 | 0 |
| T | 1 | 2881 | 4.7 | 2745 | 40.84 | 21.48 | 26.8 | 37.5 | 51.1 | 0.0 | 0.0 | 0 |
| T | 2 | 2748 | 8.7 | 2508 | 37.82 | 20.26 | 24.18 | 34.1 | 47.6 | 0.0 | <10 | 0 |
| T | 3 | 2709 | 13.5 | 2342 | 37.56 | 20.26 | 23.8 | 34.05 | 47.57 | 0.0 | <10 | 0 |
| T | 4 | 2679 | 15.6 | 2260 | 36.13 | 18.62 | 23.2 | 32.85 | 46.2 | 0.0 | <10 | <10 |
| T | 5 | 2617 | 18.1 | 2144 | 37.22 | 17.46 | 25.3 | 35.0 | 46.5 | 0.0 | 0.0 | 0 |
| T | 6 | 2448 | 15.6 | 2065 | 39.58 | 20.65 | 26.0 | 36.4 | 49.2 | 0.0 | 0.0 | 0 |
| T | 7 | 2413 | 15.1 | 2049 | 39.84 | 28.62 | 25.3 | 36.6 | 50.2 | 0.0 | 0.0 | 0 |
| T | 8 | 2278 | 36.4 | 1448 | 39.6 | 26.67 | 25.2 | 35.9 | 49.02 | 0.0 | 0.0 | 0 |
| T | 9 | 2469 | 18.4 | 2014 | 40.84 | 22.36 | 25.7 | 36.7 | 50.98 | 0.0 | 0.0 | 0 |
| T | 10 | 2245 | 15.0 | 1908 | 44.53 | 41.8 | 28.18 | 39.7 | 55.2 | 0.0 | 0.0 | 0 |
| SHBG | 0 | 3302 | 0.4 | 3288 | 45.34 | 24.56 | 28.1 | 41.0 | 57.5 | 0.0 | <10 | 0 |
| SHBG | 1 | 2881 | 4.7 | 2747 | 46.99 | 25.78 | 28.1 | 42.3 | 60.4 | 0.0 | 0.0 | 0 |
| SHBG | 2 | 2748 | 8.8 | 2507 | 43.29 | 23.91 | 26.5 | 38.9 | 54.45 | 0.0 | <10 | 0 |
| SHBG | 3 | 2709 | 14.6 | 2314 | 45.93 | 27.25 | 26.82 | 40.6 | 57.98 | 0.0 | <10 | 0 |
| SHBG | 4 | 2679 | 15.8 | 2256 | 46.26 | 27.45 | 27.37 | 40.7 | 58.32 | 0.0 | <10 | 0 |
| SHBG | 5 | 2617 | 18.4 | 2135 | 50.78 | 32.66 | 28.1 | 43.7 | 64.1 | 0.0 | <10 | 0 |
| SHBG | 6 | 2448 | 15.8 | 2060 | 47.8 | 30.34 | 27.3 | 41.15 | 60.1 | 0.0 | <10 | 0 |
| SHBG | 7 | 2413 | 15.2 | 2047 | 55.71 | 34.45 | 32.6 | 48.2 | 69.6 | 0.0 | <10 | 0 |
| SHBG | 8 | 2278 | 36.3 | 1451 | 53.85 | 30.7 | 32.85 | 47.7 | 66.6 | 0.0 | 0.0 | 0 |
| SHBG | 9 | 2469 | 18.6 | 2011 | 44.99 | 27.99 | 25.75 | 39.1 | 58.1 | 0.0 | 0.0 | 0 |
| SHBG | 10 | 2245 | 15.5 | 1896 | 45.64 | 27.44 | 25.9 | 40.2 | 59.82 | 0.0 | 0.0 | 0 |
| DHAS | 0 | 3302 | 0.3 | 3291 | 129.77 | 78.95 | 74.49 | 113.9 | 169.1 |  |  |  |
| DHAS | 1 | 2881 | 4.5 | 2750 | 130.14 | 77.64 | 74.1 | 114.75 | 170.08 |  |  |  |
| DHAS | 2 | 2748 | 8.7 | 2508 | 132.34 | 79.21 | 74.9 | 117.15 | 169.9 |  |  |  |
| DHAS | 3 | 2709 | 13.4 | 2346 | 135.29 | 82.9 | 77.35 | 119.1 | 174.75 |  |  |  |
| DHAS | 4 | 2679 | 14.4 | 2292 | 131.71 | 85.69 | 71.25 | 113.3 | 172.8 |  |  |  |
| DHAS | 5 | 2617 | 18.0 | 2147 | 128.31 | 78.46 | 72.6 | 112.8 | 166.6 |  |  |  |
| DHAS | 6 | 2448 | 15.6 | 2067 | 132.77 | 85.44 | 74.5 | 113.6 | 169.5 |  |  |  |
| DHAS | 7 | 2413 | 14.9 | 2054 | 129.34 | 83.98 | 70.12 | 111.4 | 168.97 |  |  |  |
| DHAS | 8 | 2278 | 36.4 | 1449 | 135.08 | 83.57 | 75.5 | 119.2 | 176.8 |  |  |  |
| DHAS | 9 | 2469 | 18.1 | 2023 | 124.43 | 82.81 | 68.9 | 108.6 | 161.9 |  |  |  |
| DHAS | 10 | 2245 | 15.0 | 1908 | 122.14 | 76.39 | 69.4 | 107.55 | 159.8 |  |  |  |

### Detection limits and assay changes

The documentation lists lower limits of detection (LLD) that changed over time (`visit10_Codebook-PI.pdf` p90). The lowest and highest values listed are: E2AVE 1.0 and 7.0 pg/mL; FSH 0.4 and 1.05 mIU/mL; SHBG 1.9 and 3.2 nM; T 2.0 and 2.2 ng/dL. Check that these values appear on that page: passed.

The study data recoded results below the LLD to a special value `.L` (`visit06_Codebook-PI.pdf` p9). The ICPSR files hold no Stata special missing values, and the ICPSR documentation does not say how these results were stored. `pct_below_lowest_LLD` and `pct_below_highest_LLD` give the share of reported values under each limit. They do not count results that may have been set to missing. The percent below the detection limit therefore cannot be measured from these files.

The LLD table is given by calendar date. The public files give dates only as days since the baseline interview (`visit07_Codebook-PI.pdf` p7), so a draw cannot be assigned to an assay period. No variable flags an assay change.

### Estradiol duplicate flags

The documentation says data with these flags should be left out of analyses or used with caution (`visit10_Codebook-PI.pdf` p89).

| visit | E2_flag_CV | E2_flag_difference | E2_either_flag | E2_present |
|---|---|---|---|---|
| 0 | 155 | <10 | 157 | 3293 |
| 1 | 187 | <10 | 195 | 2752 |
| 2 | 64 | <10 | 65 | 2509 |
| 3 | 20 | <10 | 21 | 2341 |
| 4 | <10 | 0 | <10 | 2265 |
| 5 | <10 | 0 | <10 | 2097 |
| 6 | <10 | 0 | <10 | 2054 |
| 7 | <10 | 0 | <10 | 2047 |
| 8 | <10 | 0 | <10 | 1450 |
| 9 | <10 | 0 | <10 | 2018 |
| 10 | <10 | 0 | <10 | 1907 |

### Blood draw timing

The protocol asked for a draw within a week of the start of menses at baseline (`visit00_Codebook-PI.pdf` p11) and within 5 days at later visits (`visit06_Codebook-PI.pdf` p11). Fewer visits have a `CYCDAY` value at each later visit; `hormone_rows_without_cycle_day` counts visits with an E2 value and no cycle day. No fasting variable is in the public files.

| visit | n | mean | sd | p25 | median | p75 | pct_day_1_to_5 | pct_day_1_to_7 | hormone_rows_without_cycle_day |
|---|---|---|---|---|---|---|---|---|---|
| 0 | 2785 | 3.81 | 1.24 | 3.0 | 4.0 | 5.0 | 92.7 | 100.0 | 508 |
| 1 | 1869 | 3.63 | 1.07 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 883 |
| 2 | 1532 | 3.61 | 1.06 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 978 |
| 3 | 1257 | 3.63 | 1.04 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1084 |
| 4 | 932 | 3.69 | 1.08 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1344 |
| 5 | 654 | 3.67 | 1.04 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1450 |
| 6 | 458 | 3.67 | 1.06 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1596 |
| 7 | 316 | 3.71 | 1.05 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1731 |
| 8 | 205 | 3.73 | 1.1 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1245 |
| 9 | 131 | 3.63 | 1.15 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1887 |
| 10 | 73 | 3.66 | 1.07 | 3.0 | 4.0 | 5.0 | 100.0 | 100.0 | 1834 |

`BLDRWAT` codes: 1 yes, per protocol; 2 yes, menses too variable; 3 yes, last attempt; 4 yes, pregnant; 5 no, not fasting and/or not in window.

| VISIT | BLDRWAT=1 | BLDRWAT=2 | BLDRWAT=3 | BLDRWAT=4 | BLDRWAT=5 |
|---|---|---|---|---|---|
| 0 | 2745 | 91 | 405 | <10 | 0 |
| 1 | 2046 | 223 | 449 | 0 | <10 |
| 2 | 1810 | 278 | 397 | 0 | <10 |
| 3 | 1759 | 238 | 331 | 0 | 0 |
| 4 | 1741 | 351 | 189 | 0 | 0 |
| 5 | 1717 | 298 | 148 | 0 | 0 |
| 6 | 1675 | 275 | 116 | 0 | 0 |
| 7 | 1598 | 354 | 105 | 0 | 0 |
| 8 | 1087 | 256 | 113 | 0 | 0 |
| 9 | 1453 | 280 | 319 | 0 | 0 |
| 10 | 1455 | 288 | 167 | 0 | 0 |

## 4. Menopause status and hormone therapy

`STATUS` codes: 1 post by BSO, 2 natural post, 3 late peri, 4 early peri, 5 pre, 6 pregnant/breastfeeding, 7 unknown due to HT use, 8 unknown due to hysterectomy (`visit06_Codebook-PI.pdf` p94).

| VISIT | STATUS=1 | STATUS=2 | STATUS=3 | STATUS=4 | STATUS=5 | STATUS=6 | STATUS=7 | STATUS=8 |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1493 | 1761 | 0 | <10 | 0 |
| 1 | 18 | 42 | 121 | 1728 | 719 | <10 | 215 | 14 |
| 2 | 40 | 142 | 208 | 1558 | 450 | <10 | 303 | 22 |
| 3 | 54 | 317 | 242 | 1404 | 306 | 0 | 333 | 37 |
| 4 | 69 | 545 | 281 | 1198 | 197 | 0 | 320 | 48 |
| 5 | 90 | 808 | 278 | 997 | 121 | <10 | 257 | 51 |
| 6 | 105 | 1011 | 242 | 737 | 81 | 0 | 205 | 60 |
| 7 | 115 | 1242 | 241 | 576 | 50 | 0 | 122 | 60 |
| 8 | 116 | 1370 | 211 | 405 | 28 | 0 | 80 | 58 |
| 9 | 135 | 1709 | 192 | 286 | 15 | 0 | 57 | 65 |
| 10 | 126 | 1692 | 139 | 169 | <10 | 0 | 42 | 62 |

| visit | STATUS_SURGICAL_n | STATUS_SURGICAL_yes | STATUS_SURGICAL_pct | HT_SINCE_LAST_n | HT_SINCE_LAST_yes | HT_SINCE_LAST_pct | HT_PAST_MONTH_n | HT_PAST_MONTH_yes | HT_PAST_MONTH_pct | HT_CURRENT_BL_n | HT_CURRENT_BL_yes | HT_CURRENT_BL_pct |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3260 | 0 | 0.0 | 0 | 0 |  | 0 | 0 |  | 3291 | 0 | 0.0 |
| 1 | 2859 | 32 | 1.1 | 2867 | 182 | 6.3 | 2867 | 138 | 4.8 | 0 | 0 |  |
| 2 | 2725 | 62 | 2.3 | 2725 | 298 | 10.9 | 2725 | 219 | 8.0 | 0 | 0 |  |
| 3 | 2693 | 91 | 3.4 | 2694 | 384 | 14.3 | 2694 | 322 | 12.0 | 0 | 0 |  |
| 4 | 2658 | 117 | 4.4 | 2658 | 444 | 16.7 | 2658 | 365 | 13.7 | 0 | 0 |  |
| 5 | 2603 | 141 | 5.4 | 2604 | 473 | 18.2 | 2604 | 404 | 15.5 | 0 | 0 |  |
| 6 | 2441 | 165 | 6.8 | 2441 | 467 | 19.1 | 2441 | 337 | 13.8 | 0 | 0 |  |
| 7 | 2406 | 175 | 7.3 | 2406 | 304 | 12.6 | 2406 | 220 | 9.1 | 0 | 0 |  |
| 8 | 2268 | 174 | 7.7 | 2274 | 215 | 9.5 | 2274 | 166 | 7.3 | 0 | 0 |  |
| 9 | 2459 | 200 | 8.1 | 2460 | 197 | 8.0 | 2460 | 153 | 6.2 | 0 | 0 |  |
| 10 | 2238 | 188 | 8.4 | 2239 | 172 | 7.7 | 2238 | 133 | 5.9 | 0 | 0 |  |

At baseline, 0 of 3291 women reported a current hormone pill, estrogen patch or hormone cream. The follow-up questions ask about use since the last visit (`visit06_Codebook-PI.pdf` p14), not current use.

## 5. Sleep, anxiety, depressive symptoms, vasomotor symptoms and covariates

Percent missing among women attending each visit. 100.0 means the item was not asked at that visit (sleep quality before visit 3; financial strain before visit 6).

| visit | attended | CESD_TOTAL | ANX4_SUM | SLEEPQL | TRBLSLE | WAKEUP | WAKEARL | HOTFLAS | NITESWE | AGE | BMI | SMOKERE | INCOME | HOW_HAR |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 3302 | 1.2 | 1.3 | 100.0 | 0.4 | 0.5 | 0.5 | 0.5 | 0.5 | <10 | 1.3 | 0.9 | 2.7 | 100.0 |
| 1 | 2881 | 1.1 | 1.6 | 100.0 | 0.9 | 0.8 | 0.9 | 0.9 | 1.2 | <10 | 4.0 | 1.0 | 4.0 | 100.0 |
| 2 | 2748 | 1.2 | 2.7 | 100.0 | 2.0 | 2.0 | 2.0 | 1.9 | 2.1 | <10 | 5.4 | 2.0 | 6.1 | 100.0 |
| 3 | 2709 | 1.0 | 4.9 | 4.2 | 4.0 | 3.9 | 4.0 | 3.7 | 3.8 | <10 | 7.4 | 3.5 | 8.5 | 100.0 |
| 4 | 2679 | 2.6 | 6.3 | 5.9 | 6.0 | 5.9 | 6.0 | 4.3 | 4.5 | <10 | 8.8 | 4.6 | 11.0 | 100.0 |
| 5 | 2617 | 3.5 | 7.9 | 7.8 | 7.8 | 7.8 | 7.8 | 4.8 | 4.9 | 0.0 | 12.6 | 4.7 | 12.2 | 100.0 |
| 6 | 2448 | 5.6 | 10.6 | 11.4 | 11.4 | 11.4 | 11.3 | 5.0 | 5.0 | <10 | 12.5 | 4.9 | 15.2 | 11.2 |
| 7 | 2413 | 6.5 | 6.0 | 7.2 | 7.1 | 7.2 | 7.1 | 1.5 | 1.5 | <10 | 12.6 | 1.5 | 11.1 | 6.4 |
| 8 | 2278 | 31.8 | 6.1 | 32.3 | 6.7 | 6.7 | 6.7 | 1.9 | 1.8 | <10 | 26.8 | 1.5 | 35.3 | 6.4 |
| 9 | 2469 | 17.7 | 7.7 | 18.3 | 17.0 | 17.0 | 17.0 | 2.6 | 2.6 | <10 | 15.8 | 2.5 | 22.8 | 8.5 |
| 10 | 2245 | 7.1 | 7.4 | 7.5 | 7.5 | 7.6 | 7.6 | 2.0 | 2.0 | <10 | 13.3 | 1.8 | 12.4 | 7.7 |

`CESD_TOTAL` and `ANX4_SUM` are provisional scores built by this project (see step 8 of `notebooks/03_data_preparation.ipynb`). Neither score is defined in the SWAN codebooks: the CES-D documentation says only that scores can be created from the items (`visit06_Codebook-PI.pdf` p8), and no anxiety score is given.

| score | visit | n | mean | sd | p25 | median | p75 |
|---|---|---|---|---|---|---|---|
| CESD_TOTAL | 0 | 3264 | 10.72 | 9.74 | 3.0 | 8.0 | 15.0 |
| CESD_TOTAL | 1 | 2848 | 9.33 | 9.06 | 3.0 | 7.0 | 13.0 |
| CESD_TOTAL | 2 | 2716 | 9.22 | 8.98 | 3.0 | 7.0 | 13.0 |
| CESD_TOTAL | 3 | 2681 | 9.06 | 8.69 | 2.0 | 7.0 | 13.0 |
| CESD_TOTAL | 4 | 2609 | 9.13 | 8.86 | 2.0 | 7.0 | 13.0 |
| CESD_TOTAL | 5 | 2525 | 9.11 | 8.58 | 3.0 | 7.0 | 13.0 |
| CESD_TOTAL | 6 | 2311 | 8.58 | 8.87 | 2.0 | 6.0 | 12.0 |
| CESD_TOTAL | 7 | 2255 | 8.41 | 8.79 | 2.0 | 6.0 | 12.0 |
| CESD_TOTAL | 8 | 1553 | 8.18 | 8.31 | 2.0 | 6.0 | 12.0 |
| CESD_TOTAL | 9 | 2032 | 8.11 | 8.31 | 2.0 | 5.0 | 11.0 |
| CESD_TOTAL | 10 | 2086 | 7.92 | 8.31 | 2.0 | 5.0 | 11.0 |
| ANX4_SUM | 0 | 3260 | 6.5 | 2.4 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 1 | 2836 | 6.33 | 2.33 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 2 | 2675 | 6.29 | 2.34 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 3 | 2577 | 6.31 | 2.33 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 4 | 2509 | 6.3 | 2.35 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 5 | 2409 | 6.32 | 2.35 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 6 | 2188 | 6.21 | 2.26 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 7 | 2269 | 6.32 | 2.5 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 8 | 2138 | 6.14 | 2.24 | 5.0 | 6.0 | 7.0 |
| ANX4_SUM | 9 | 2278 | 6.06 | 2.15 | 4.0 | 6.0 | 7.0 |
| ANX4_SUM | 10 | 2079 | 6.06 | 2.2 | 4.0 | 6.0 | 7.0 |

Time-invariant variables, one row per woman (education and financial strain at entry come from the screener):

| variable | code | women |
|---|---|---|
| RACE | 1 | 934 |
| RACE | 2 | 250 |
| RACE | 3 | 281 |
| RACE | 4 | 1552 |
| RACE | 5 | 285 |
| DEGREE_SCR | 1 | 238 |
| DEGREE_SCR | 2 | 581 |
| DEGREE_SCR | 3 | 1051 |
| DEGREE_SCR | 4 | 661 |
| DEGREE_SCR | 5 | 740 |
| DEGREE_SCR | missing | 31 |
| HOW_HARD_SCR | 1 | 306 |
| HOW_HARD_SCR | 2 | 1006 |
| HOW_HARD_SCR | 3 | 1968 |
| HOW_HARD_SCR | missing | 22 |
| SMOKER_SCR | 0 | 2670 |
| SMOKER_SCR | 1 | 558 |
| SMOKER_SCR | missing | 74 |

Study site is not in the public files, so it cannot be used as a covariate.

## 6. Analytic sample at cognitive visits

| step | woman_visits | women |
|---|---|---|
| woman-visits with any cognitive score | 10439 | 2666 |
| ... and SDMT, E2 and FSH at the same visit | 9662 | 2560 |
| ... and sleep quality, ANX4_SUM and CESD_TOTAL | 9354 | 2522 |
| ... and E2 quality flag not set | 9341 | 2522 |

## 7. Problems found

- Below-LLD hormone results: their coding in the ICPSR files is unknown, so the percent below detection cannot be measured.
- Assay periods cannot be assigned, because calendar dates are not in the public files.
- Visit 9 tested only women not tested at visit 8. The reason has not been found in the documentation.
- Some SDMT tests were given not per protocol (status 10), and some visit 7 records have more items correct than attempted; both are kept and flagged.
- Some visit 4 Digits Backward totals exist despite a not-administered code in a trial item.
- No study site, fasting status or actigraphy variables are in the public files.
- Visit 8 has more missing data than the visits around it (E2 36.3%, CES-D total 31.8%, sleep quality 32.3%, BMI 26.8% missing). The reason has not been checked in the documentation.

## 8. Assumed rather than confirmed

- `COG_OCCASION` counts visits with any of four scores; a woman tested on some but not all tests counts as tested.
- `HT_SINCE_LAST` and `HT_PAST_MONTH` exclude birth control pills and use medication slots 1 and 2 only.
- `CESD_TOTAL` reverses the four positively worded items (GOOD, HOPEFUL, HAPPY, ENJOY) and scores items 0 to 3. This scoring is not stated in the SWAN codebooks.
- `ANX4_SUM` uses four symptom items chosen by this project.
- `CYCDAY` is read as the day of the menstrual cycle with day 1 as the first day of bleeding; the codebook gives only "Day of cycle".
