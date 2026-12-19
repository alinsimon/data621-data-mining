# Independent Analysis and Reproducibility Review

**Contributor:** Ciara Bonnett-Jones

## Contribution

I independently executed the project's data and analysis
notebooks, including data acquisition, exploration,
preparation, descriptive analysis, analytic sample
construction, mixed-effects modeling, sensitivity
analyses, results summaries, figure generation, and
model validation.

## Results Verification

I compared the generated statistical tables against
the existing results in the group GitHub repository.

The main model effects, sensitivity analysis agreement,
and overall model validation summary matched.

After accounting for differences in CSV line endings,
only three tables showed remaining differences:

- model_diagnostics.csv: negligible numerical differences.
- model_icc.csv: negligible numerical differences.
- val_linearity_bins.csv: differences in the allocation
  of within-woman sleep difficulty observations across
  bins, while the total remained 3,113 observations.

The exact cause of the binning differences was not
established. However, the overall validation summary
and primary model results remained consistent.

## Conclusion

The independent execution reproduced the primary
statistical findings and sensitivity analysis conclusions.
The validation summary also matched the existing results.

The original analysis files were preserved to avoid
unnecessary changes to the group's existing work.
