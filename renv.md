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

do I need to create new project to use renv--give step step instruction?

Short answer:

You don’t have to create a new project to use renv,

but it is strongly recommended to use renv inside an RStudio Project, one project per analysis/model (exactly what OPSS would expect).

I’ll give you a clear step-by-step guide for the recommended way.

✅ Option A (recommended): New RStudio Project + renv
🔹 Step 1 – Create a new RStudio Project

In RStudio, go to: File → New Project…

Choose:

“New Directory” if you want RStudio to create a brand-new folder

or “Existing Directory” if you already have a folder for this work (e.g. OPSS_detriment_model)

Give the project a name (e.g. opss_detriment_model) and choose where to save it.

Click Create Project.

RStudio will restart and now everything is bound to that project folder.

🔹 Step 2 – Install renv (only once on your machine)

In the Console:

```r
install.packages("renv")

```

Let it finish.

🔹 Step 3 – Initialise renv in this project

Still in the Console:

```r
renv::init()
```

What this does:

Creates an renv/ folder inside your project

Creates renv.lock (the lockfile with all package versions)

Adds code to .Rprofile so the project uses its own library

You’ll see messages like “Discovering package dependencies”, “Creating lockfile” – that’s normal.

🔹 Step 4 – Install packages inside the renv project

From now on, install packages as usual, but they’ll be recorded by renv for this project only.

Example:

```r
install.packages("tidyverse")
install.packages("readxl")
install.packages("janitor")

```
Then use them:

```r
library(tidyverse)
library(readxl)
library(janitor)

```
🔹 Step 5 – Snapshot the environment (save package state)

Once you’ve installed the packages you need:

```r
renv::snapshot()

```
This updates renv.lock so that anyone (or future you) can reproduce exactly the same package versions.

🔹 Step 6 – Later, on a new machine / fresh clone

If you (or OPSS) open this project on another computer:

```r
renv::restore()
```
That reads renv.lock and installs the correct package versions.

✅ Option B: Use renv in an existing folder (no new project)

You can run renv in any folder, even without creating an RStudio Project:

Set your working directory to that folder (or open it in RStudio).

Run:
```r
install.packages("renv")   # if not installed yet
renv::init()

```
This works, but:

Using an RStudio Project is cleaner and more professional

For the OPSS model, a project + renv is exactly the “best practice” story you can tell in interview.

🧠 Interview-style explanation you can give

“For each analytical model, I set up a dedicated RStudio Project and initialise renv (renv::init()). All package installs are then tracked at project level, and I periodically call renv::snapshot() to update the lockfile. This means OPSS economists can later run renv::restore() and recreate exactly the same environment, ensuring full reproducibility and avoiding ‘it works on my machine’ issues.”

<img width="1378" height="948" alt="image" src="https://github.com/user-attachments/assets/44dba268-770e-49ff-8445-ee509540f78c" />

<img width="1350" height="822" alt="image" src="https://github.com/user-attachments/assets/8328436b-05ac-4422-9a6d-b505486490b3" />

```r
file.edit("renv.lock")

```
This opens the lockfile in the RStudio editor.

Method 3 — Print the contents in the console

```r
cat(readLines("renv.lock"), sep = "\n")

```
This prints the file text in the console.

🧠 What does the lockfile contain?

It includes:

Package names

Versions

CRAN hashes

R version

Dependencies

Source (CRAN / GitHub / local)

It ensures any colleague or future you can run:

```r
renv::restore()

```

and recreate exactly the same environment, package by package.

🧪 Check your renv status

Try:

```r
renv::status()

```
<img width="1286" height="580" alt="image" src="https://github.com/user-attachments/assets/878190d0-660b-4a37-aa6e-4af9031e9f11" />

Finding renv.lock file:

<img width="1454" height="970" alt="image" src="https://github.com/user-attachments/assets/48d631e5-fbc6-43c5-852a-c1d6af4bbf8f" />

----
Source: https://www.youtube.com/watch?v=Oen9xhEh8PY

pronunciation of renv: R+env (R env)
Some version of a package changes and that creates a problem-it behaves different. To overcome this problems renv is created. It is super easy to automatically document versions and restore versions with renv. To do that all you need is four functions:

<img width="1822" height="980" alt="image" src="https://github.com/user-attachments/assets/7e886aec-c602-4930-87ad-5787facb7171" />

You need init() function to initialise your project, you need install function to install the packages of your project. You need snapshot function to document the version of the packages. You need restore function to restore versions if that ever necessary.

Now let's go to R studio and see how these packages work.

Lets install deplyr (dipliar) and lubridate (lubridate) packages

<img width="678" height="362" alt="image" src="https://github.com/user-attachments/assets/e0d78760-682f-429d-970c-d26d1686a747" />

When we created the project we did not activate renv:

<img width="880" height="624" alt="image" src="https://github.com/user-attachments/assets/d8b43348-b9dc-48ac-bb7e-5de35e8d91a9" />

However we can do it easily:
we remove lubridate library and type

```r
renv::init()

```

This will initialise renv project for me:

<img width="2082" height="1104" alt="image" src="https://github.com/user-attachments/assets/5662bed5-d0e6-4d81-a9b2-2b4d7b900fb0" />

You can see whole bunch of packaging happening in the console here:

<img width="2032" height="868" alt="image" src="https://github.com/user-attachments/assets/80f0d14a-b582-4a0b-b53c-bd45034792fc" />

It will packages and their dependencies:

<img width="1120" height="1066" alt="image" src="https://github.com/user-attachments/assets/7540311d-b5de-4104-8f99-ae643d203f01" />

It will also record the version of R we are using.

Everything is written in lockfile while it sounds complicated, it is really simple, nothing fancy:
<img width="984" height="1096" alt="image" src="https://github.com/user-attachments/assets/1e7b9e60-4bfe-49f7-9af6-0e974bdca751" />

if you look at the file, you will see there is file called renv.lock file.

<img width="1606" height="1140" alt="image" src="https://github.com/user-attachments/assets/aa76e869-806b-4758-825b-bf9ef93d8bae" />

It will describe package, version etc of my file:

<img width="2220" height="1218" alt="image" src="https://github.com/user-attachments/assets/c7b7d46d-b7b0-4f6a-a954-7b108aafd528" />

Important is it is documented R version and where the packages are coming from:

<img width="2304" height="1156" alt="image" src="https://github.com/user-attachments/assets/be4c0d04-268b-4d96-87da-970334520421" />

Then for each package you will find some information (version, some other requirements each package has):

<img width="1282" height="650" alt="image" src="https://github.com/user-attachments/assets/89249856-d34e-4035-aa08-c613b52f081b" />

These are nothing but a list of packages and their dependencies you need to use.

You could do it in a text file or a JSON file.

Now what will happen if we want to load undocumented package say lubridate:

```r
library(lubridate)
```

This will give error message:

<img width="2130" height="1136" alt="image" src="https://github.com/user-attachments/assets/9fe4289e-2481-4d10-ac03-6c6e4b4dc888" />

If you remember we successfully loaded lubridate before initialising renv:

<img width="938" height="452" alt="image" src="https://github.com/user-attachments/assets/9ba65faa-1043-4d71-9e11-e0bfff7d56bb" />

But we can't load it after initialising renv:

<img width="2432" height="1168" alt="image" src="https://github.com/user-attachments/assets/4f61939a-ceca-40e5-9d99-ba0f5a6bc818" />

So before initialising renv we installed lubridate so we could load it. But after initialising renv--the system will only load those packages that are installed after initialising renv with its facilities that is using renv.install:

<img width="1228" height="458" alt="image" src="https://github.com/user-attachments/assets/aa5d7fcf-4760-4a0d-bceb-3c80962b572b" />
Now once we install the package, if we want it to record in lock file we have to snapshot command. Otherwise it will load but you will see it in lock file.

So renv package is very important when we clone the project--it says what packages to install. If we do not clone the package we can call restore function to restore the packages mentioned in the lock file.

See inside renv directory, there is a library folder with all the libraries installed for this package
<img width="2354" height="1248" alt="image" src="https://github.com/user-attachments/assets/cd8db514-92e1-4e63-97f7-cf8a79282020" />
 if we delete the library folder, then restore function will install all the required packages based on the lock file.
Time:6:07