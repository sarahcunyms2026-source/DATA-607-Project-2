# DATA-607-Project-2

**DATA 607: Data Acquisition and Management** | CUNY School of Professional Studies | M.S. in Data Science

**Student:** Sarah Abdelrahman

**Instructor:** Prof. Darwhin Gomez

## Project 2: Data Transformations

This project tidies three independent, structurally wide datasets with **tidyr** and **dplyr** in R, then analyzes the tidy data. Each dataset has its own Quarto file. The raw wide data is kept unchanged as a `.csv` in `data/`.

| # | Dataset | Quarto file | Raw data | Published report |
|---|---------|-------------|----------|------------------|
| 1 | World Bank Urban Population (2000–2017) | [project2_world_bank_pop.qmd](project2_world_bank_pop.qmd) | [world_bank_pop_wide.csv](data/world_bank_pop_wide.csv) | [RPubs](https://rpubs.com/SarahMSDS/data607-project2-world-bank-pop) |
| 2 | WHO Tuberculosis Cases (1980–2013) | [project2_who_tb.qmd](project2_who_tb.qmd) | [who_tb_wide.csv](data/who_tb_wide.csv) | [RPubs](https://rpubs.com/SarahMSDS/data607-project2-who-tb) |
| 3 | World Telephones by Region (1951–1961) | [project2_world_phones.qmd](project2_world_phones.qmd) | [world_phones_wide.csv](data/world_phones_wide.csv) | [RPubs](https://rpubs.com/SarahMSDS/data607-project_2-world_phones) |

## What each file does

1. **Raw data**: imports the wide `.csv` from `data/`.
2. **Tidying**: reshapes wide to long (`pivot_longer()`), normalizes variables (`separate_wider_delim()`, `pivot_wider()`, recoding), renames to `snake_case`, and documents how missing or inconsistent values are handled.
3. **Analysis**: uses only the tidy data, with summary tables, ggplot2 charts, and written conclusions.

## How to run

1. Clone or download this repository.
2. Open any `.qmd` file in RStudio. Keep the `data/` folder in the same directory.
3. Install the packages if needed:
   ```r
   install.packages(c("readr", "tidyr", "dplyr", "ggplot2", "knitr", "scales"))
   ```
4. Click **Render**.
