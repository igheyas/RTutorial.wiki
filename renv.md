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
install.packages("ggplot2")

```
Snapshot the environment:
```r
renv::snapshot()
```

Restore on another machine:

```r
renv::restore()
```


Source: https://www.youtube.com/watch?v=Oen9xhEh8PY
Some version of a package changes and that creates a problem-it behaves different. To overcome this problems renv is created. It is super easy to automatically document versions and restore versions with renv. To do that all you need is four functions:

<img width="1822" height="980" alt="image" src="https://github.com/user-attachments/assets/7e886aec-c602-4930-87ad-5787facb7171" />

You need init() function to initialise your project, you need install function to install the packages of your project. You need snapshot function to document the version of the packages. You need restore function to restore versions if that ever necessary.

Time:0.41