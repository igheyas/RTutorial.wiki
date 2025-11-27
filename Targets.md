🌟 1. targets — Reproducible Pipelines in R
✔ What it is

targets is an R package for building reproducible workflows.

It automatically:

runs tasks in the correct order

skips tasks that are already up-to-date

caches results

allows parallel processing

tracks dependencies

✔ Why it matters (interview answer)

targets provides a reproducible, dependency-managed pipeline in R. It ensures that each step of a workflow only runs when needed, improving efficiency and reproducibility.

✔ Example workflow

Create a _targets.R file:

```r
library(targets)

list(
  tar_target(data, read_csv("data.csv")),
  tar_target(clean, clean_data(data)),
  tar_target(model, lm(y ~ x, data = clean)),
  tar_target(report, rmarkdown::render("report.Rmd"))
)

```
Run the pipeline:

```r
tar_make()

```