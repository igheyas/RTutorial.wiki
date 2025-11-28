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
---Attempt2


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

```r
install.packages("targets")
library(targets)

```

<img width="1162" height="396" alt="image" src="https://github.com/user-attachments/assets/a3e50b2f-d774-43d3-8393-46e112a86155" />

```r
_targets.R

```

<img width="572" height="174" alt="image" src="https://github.com/user-attachments/assets/598d448d-c6c5-4e3d-9513-aec662b9e9bd" />
<img width="572" height="174" alt="image" src="https://github.com/user-attachments/assets/eecac73e-ed0b-495f-9247-80588c8b0480" />


```r
library(targets)
library(tidyverse)

# Set target options (optional but recommended)
tar_option_set(packages = c("tidyverse"))

# Pipeline definition
list(
  tar_target(
    raw_data,
    iris
  ),
  
  tar_target(
    clean_data,
    raw_data %>%
      filter(Species != "setosa")
  ),
  
  tar_target(
    model,
    lm(Sepal.Length ~ Sepal.Width + Petal.Length, data = clean_data)
  ),
  
  tar_target(
    summary_output,
    summary(model)
  )
)

```
In the above each step of workflow starts by tar_target and then provided the name of the step like mode, summary_output

<img width="1306" height="864" alt="image" src="https://github.com/user-attachments/assets/7c3cabb0-3a23-4078-9c98-02f11f1030e6" />

```r
tar_make()

```

<img width="1036" height="660" alt="image" src="https://github.com/user-attachments/assets/2597179e-982f-476f-b50c-21f5fb30222d" />

```r
tar_read(summary_output)

```

<img width="1326" height="1078" alt="image" src="https://github.com/user-attachments/assets/9582cb3b-6d29-4b39-95c1-61e582a55662" />

<img width="1642" height="452" alt="image" src="https://github.com/user-attachments/assets/fcf47888-d5db-4a1b-a12f-381ed67159f8" />

<img width="940" height="250" alt="image" src="https://github.com/user-attachments/assets/f329a450-7963-4366-a0e4-107094af5767" />


✔ What You Should Learn Next (to be practitioner-level)

These topics are essential for the OPSS detriment model:

1. tar_target() options

(e.g., storing files, setting pattern)

2. Dynamic branching

Running models for multiple groups automatically.

3. Using functions in targets

Moving code into proper R scripts.

4. Producing structured outputs

CSV, Excel, RDS files for OPSS analysts.

5. Using tar_visnetwork()

To visualise the pipeline graph.

6. Using tar_make_clustermq()

Parallel execution (if needed).

<img width="1684" height="902" alt="image" src="https://github.com/user-attachments/assets/d7feef62-331b-4528-94d4-aad3bada3d82" />

<img width="1468" height="1026" alt="image" src="https://github.com/user-attachments/assets/00927c72-23b3-4051-ad59-98e9908c8b5c" />

<img width="1192" height="816" alt="image" src="https://github.com/user-attachments/assets/93024c51-d338-4733-bae2-2c0104e4219f" />

<img width="1476" height="1026" alt="image" src="https://github.com/user-attachments/assets/f52ed272-7263-4894-bcfd-84313d9b78b8" />
<img width="1532" height="1072" alt="image" src="https://github.com/user-attachments/assets/33db2078-e4cc-44c2-a033-3e4d218123a3" />
<img width="1320" height="420" alt="image" src="https://github.com/user-attachments/assets/3288fb9f-23e4-4d11-bb8e-e96f1491e1af" />

<img width="940" height="250" alt="image" src="https://github.com/user-attachments/assets/7e9154fd-c2df-49c4-9af4-365388e4ab7d" />

```r
tar_target(name, command)

```