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

``````````````Attempt2


<img width="1728" height="1104" alt="image" src="https://github.com/user-attachments/assets/f2a98f05-7054-443a-8c2f-d4b793d052dc" />

using

```r
tar_make()

```

<img width="674" height="192" alt="image" src="https://github.com/user-attachments/assets/1f1b6078-f0e3-4fe2-8a0e-e8c1081ef70c" />

```r
tar_read(target_name)

```

<img width="1652" height="886" alt="image" src="https://github.com/user-attachments/assets/26dc4674-0e5f-4090-a6d9-848b6a827d14" />
