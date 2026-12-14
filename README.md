# DATA 621 Data Mining

This repository contains course assignments and course project work for DATA 621.

## Collaborators

The collaborators for this repository are:

1. Alinzon Simon
2. Ciara Bonnett Jones
3. Denise Atherley
4. Jane Song
5. Joao Deoliveira

## Folders

Each homework has its own folder. The homework folder contains the assignment instructions, data, notebooks, and report.

The course project has separate folders for its data, notebooks, and report.

```text
homeworks/
  hw01/
    instructions/
    data/
    notebooks/
    report/
```

The homework and project folders are kept separate so that files from one assignment do not get mixed with files from another.

For a homework completed in R or Python, keep one complete notebook in `notebooks/` and place the exported PDF in `report/`. Keep the assignment instructions PDF in `instructions/`.


## Getting started

Use VS Code with the Jupyter extension to work with both R and Python notebooks. The steps below are written for Windows.

### 1. Install the required software

Install these before opening the notebook:

- R from [CRAN](https://cran.r-project.org/bin/windows/base/)
- Python from [python.org](https://www.python.org/downloads/windows/)
- VS Code

During the Python installation, enable the option to add Python to `PATH` if it is offered.

Install these VS Code extensions:

- Jupyter (`ms-toolsai.jupyter`)
- Python (`ms-python.python`)
- R (`REditorSupport.r`)

### 2. Set up Python and Jupyter

Open this repository in VS Code. In the VS Code terminal, run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell does not allow the activation script, run the commands without activation:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 3. Set up R and register the R kernel

Make sure `Rscript` is available in the VS Code terminal. Test it with:

```powershell
Rscript --version
```

Then run the setup script from the repository root:

```powershell
Rscript setup_r.R
```

The script installs the R packages used in the course and registers the R kernel with Jupyter. It is safe to run again because already-installed packages are skipped.

### 4. Verify the kernels

Run this command in the VS Code terminal:

```powershell
python -m jupyter kernelspec list
```

The list should include `ir` or `R` and `python3`. If the command is not found, use the Python executable from the virtual environment:

```powershell
.\.venv\Scripts\python.exe -m jupyter kernelspec list
```

### 5. Open the notebook

Open `homeworks/hw01/notebooks/hw01_moneyball_analysis.ipynb` in VS Code. Select **Select Kernel** in the upper-right corner, choose **Jupyter Kernel**, and select **R** or **ir**.

Run the notebook from the first cell through the last cell. Export the completed notebook as a PDF in `homeworks/hw01/report/`.

## Final project: Memory during perimenopause

**Research question:** What factors are linked to more trouble with memory during perimenopause?

**Hypothesis:** We expect lower memory test scores to go with lower estradiol, higher follicle-stimulating hormone (FSH), more trouble sleeping, and more anxiety.

We use data from the Study of Women's Health Across the Nation (SWAN) to see how memory scores change over time and how those changes differ from woman to woman. We also check whether the link between hormone levels and memory is stronger when women have more trouble sleeping or report more anxiety. The study can show links, but it cannot tell us what caused the memory problems.

Everything for the project is in `final_project/`, and the paths below are relative to that folder. The Python environment (`.venv`) and `requirements.txt` stay at the repository root and are shared with the homework.

The code is shared in this repository. The data are not. Each teammate downloads the data and builds a local copy in `final_project/data/`, which Git ignores.

### Data source and why it is downloaded by hand

We use the public-use SWAN files from ICPSR (the Inter-university Consortium for Political and Social Research): the baseline visit, follow-up visits 1 to 10, and the Cross-Sectional Screener. The NIA Aging Research Biobank also holds SWAN data, but it releases them only to approved research requests, so we do not use it.

We first tried a script that downloaded the files automatically. ICPSR's Cloudflare security check blocks it, so each zip file is downloaded by hand in a normal browser. `notebooks/01_data_acquisition.ipynb` explains this in more detail and lists the 13 studies with their links.

### Getting the data

1. Set up Python as described in "Getting started" above (`python -m venv .venv`, then `pip install -r requirements.txt`).
2. Create a free ICPSR account and sign in.
3. For each study listed in `notebooks/01_data_acquisition.ipynb`, open its page, choose **Download > Stata** and accept the Terms of Use. Put every zip, unchanged, into `final_project/data/raw/icpsr/zips/`.
4. Run the first two notebooks:
   - `notebooks/01_data_acquisition.ipynb`: checks the zips, extracts the data files and codebooks into `data/raw/swan/`, and writes `docs/data_manifest.md`.
   - [Data exploration notebook](./final_project/notebooks/02_data_exploration.ipynb): a plain-language project glossary, sample sizes, retention, missing-value codes and a search of variable labels.
5. Run the [data preparation notebook](./final_project/notebooks/03_data_preparation.ipynb). It builds every file the analysis needs, in one place:
   - Steps 1 to 5: `data/derived/swan_wide.parquet` (one row per woman) and `data/derived/swan_long_repeated.parquet` (one row per woman per visit, every repeated variable), with summary tables `results/tables/prep_*.csv`.
   - Step 6: the text of every codebook page, saved to `data/derived/codebook_pages.parquet`.
   - Step 7: `docs/variable_map.csv`. Each row gives a concept, its variable stem, the visits that have it, its coding, the ICPSR codebook page that defines it, and the documentation pages behind the notes. Each cited page is checked for the quoted text. Concepts with no variable in the public-use files are listed as "not found".
   - Step 8: the analysis file `data/derived/swan_long.parquet` (one row per woman per visit, with the variables in the variable map, the testing occasion number `COG_OCCASION` and the other columns described in that step).
   - Step 9: quality-control tables `results/tables/qc_*.csv` and the report `docs/qc_report.md`, written from those tables.
6. Run the [descriptive analysis notebook](./final_project/notebooks/04_descriptive_analysis.ipynb). It explains where the analysis data come from and draws 8 figures from `data/derived/swan_long.parquet`, with a caption and a summary table under each one. No pictures are stored in the repository. Set `SAVE_FILES = True` in its setup cell to also export them to `results/figures/` and `results/tables/`.
7. Compare the checksums in your `docs/data_manifest.md` with the committed copy. Matching checksums mean your files are the same as everyone else's.

The project has notebooks only, no separate scripts. Notebooks 02 and 03 each define the same reading and cleaning functions in their setup section (notebook 04 needs only the `<10` rule). If you change one of these functions, change it in each notebook.

### Keeping data out of Git

Shared files (notebooks, tables, figures, reports) may hold only counts and summary statistics, never rows for individual women. Counts under 10 women are shown as `<10`. Clear notebook outputs before committing. Before each commit, run [00_check_before_commit.ipynb](./final_project/notebooks/00_check_before_commit.ipynb) and then clear its outputs.

It lists any data-format file, any file over 5 MB, any table file outside the folders for summary tables, and any notebook in `notebooks/` with saved outputs that Git would pick up.
