2. renv — Project Environments for Reproducibility
✔ What it is

renv manages project-specific package versions, similar to Python's virtual environments.

✔ Why it matters

renv ensures that other people (or future you) can reproduce your R environment exactly, avoiding “it works on my machine” problems.

✔ Basic usage

Initialise a project environment:

```r
renv::init()

```

Install packages normally:

```r
renv::snapshot()
```

Restore on another machine:

```r
renv::restore()
```