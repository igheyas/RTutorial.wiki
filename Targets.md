Package Targets
Source: https://www.youtube.com/watch?v=UQk0LMLoJKQ
<img width="1682" height="882" alt="image" src="https://github.com/user-attachments/assets/9cdb26cb-bb73-4527-bae2-078944d9e000" />
<img width="1820" height="974" alt="image" src="https://github.com/user-attachments/assets/d34ac74c-7257-485d-aeef-9c4cef4bfe3c" />
<img width="1710" height="874" alt="image" src="https://github.com/user-attachments/assets/4fb7161a-d32e-4454-be75-f355de227594" />

<img width="1586" height="1088" alt="image" src="https://github.com/user-attachments/assets/9faadc5f-2d70-4517-97b7-e14dc7618d88" />
Now Part1 is some context why you may want to use it:

<img width="1902" height="1182" alt="image" src="https://github.com/user-attachments/assets/2866e7ea-181e-408a-b555-96793ea2f18c" />
Reproducibility means using your data and run through the same analysis and get exactly the same result.

<img width="1498" height="604" alt="image" src="https://github.com/user-attachments/assets/d633dcf3-7272-4ce2-967f-55d8e9a04348" />

see we got rae csv data, we got scripts for data preprocessing, modelling, post processing, visualisation etc. 

<img width="1500" height="762" alt="image" src="https://github.com/user-attachments/assets/e8e139b1-9225-49c1-9d4b-78201d4f164d" />
Scenario1: your collaborator may tell you run the codes again because they got some error. Now you made it reproducible so no problem--however it will take long time.
Another scenario is that you have some workflow
<img width="1506" height="536" alt="image" src="https://github.com/user-attachments/assets/3fb6a115-28cf-4333-b6ae-1f52af294d0d" />

This workflow is getting complicated:
<img width="1518" height="752" alt="image" src="https://github.com/user-attachments/assets/d393b8e7-9b51-4d23-88a3-4b5c5a0142a2" />

All works are not sequential---some are parallel:

<img width="220" height="642" alt="image" src="https://github.com/user-attachments/assets/7b4afb5b-dd03-4487-9102-7b2ebff61e4e" />
These are getting really messy and you are loosing track of relationships

<img width="1404" height="792" alt="image" src="https://github.com/user-attachments/assets/f766727a-e981-452d-984a-0ab5e03c9be1" />

The above two scenarios are the problems of workflow management:

<img width="1380" height="622" alt="image" src="https://github.com/user-attachments/assets/b8e48265-2ffb-476f-9f8a-5aaec94ff86e" />

<img width="1952" height="1182" alt="image" src="https://github.com/user-attachments/assets/17f8267f-dad3-4b87-b71a-51d4c5161cc3" />

So what's happen we do not say target which script should be run after which script or which script should be run in parallel--it learns it from how you run the scripts. Python also have similar package like target.
Target package is scalable meaning it can be run for complex project, for simple project.

here is an example of dependency graph here:

<img width="1280" height="476" alt="image" src="https://github.com/user-attachments/assets/ee3f7718-6678-46c5-8b22-cc83b5f9a005" />

<img width="1792" height="860" alt="image" src="https://github.com/user-attachments/assets/32486989-e5aa-4b9f-8376-06b0afa427c4" />

The best way to learn is through demonstration. Install the demo project using the following code:

<img width="1818" height="600" alt="image" src="https://github.com/user-attachments/assets/6e99671f-7f8f-49d3-91fc-94a2ba4b5ce1" />

After installation, a new R-script will be opened up which looks as follow:

<img width="2122" height="1264" alt="image" src="https://github.com/user-attachments/assets/2421b73e-3e36-45eb-becc-01ab336113c0" />
The above is what this demo project looks line. In right bottom-hand bin, there is a dataset (csv file).

In R folder, there are two R scripts in which there are functions:
<img width="856" height="554" alt="image" src="https://github.com/user-attachments/assets/157d6da0-b5c8-42f2-b21f-0cd3a5f46df9" />
We can also see Tidyverse, janiter package.
The following might be the workflows:

<img width="1042" height="724" alt="image" src="https://github.com/user-attachments/assets/95c70a74-cbca-47ec-b071-e9868ae846e3" />

It might look slightly different than your typical anlysis project.

At the top, we see tidyverse and janiter packages are loaded:
<img width="1154" height="780" alt="image" src="https://github.com/user-attachments/assets/11a51826-2de2-42e0-b27b-d6f4cb93a1a1" />

then we have data file

<img width="1110" height="160" alt="image" src="https://github.com/user-attachments/assets/e360eb9c-ef7e-477f-b5cc-6a6d82d99be0" />

Then get_data function:

<img width="1206" height="618" alt="image" src="https://github.com/user-attachments/assets/54637abc-d47d-4b78-8c96-884f4e8e0369" />

so it takes a data file and then does some data wrangling tasks. So if we run that by typing get_data(file)--inside the parenthesis you need to give the full file path---if we run that, we get the following:
<img width="1204" height="436" alt="image" src="https://github.com/user-attachments/assets/4487e10b-0786-40ea-8845-07dc8c77e20f" />

we can store them as:

<img width="468" height="110" alt="image" src="https://github.com/user-attachments/assets/78e4467a-a545-486f-acb6-20bb8a67228d" />

Then in this fit_model script has functions --again a little different. 
If you see it carefully, it takes some data and fits some linear model.

<img width="1164" height="420" alt="image" src="https://github.com/user-attachments/assets/1386809e-5d68-46f7-b235-4dafdd0525e0" />

See it has some linear regression function with features body mass, sex and the interaction between body mass and sex:

<img width="914" height="82" alt="image" src="https://github.com/user-attachments/assets/33ade9f6-a40e-4299-a553-2b4a1373104f" />

In addition there is another linear model without any interaction terms:
<img width="964" height="320" alt="image" src="https://github.com/user-attachments/assets/58d0cd83-c28f-4cc9-b965-e6dbe3254757" />

Now we load ft_lm_full function
<img width="514" height="182" alt="image" src="https://github.com/user-attachments/assets/18ac7dbc-5600-4753-ace9-e95d5e385bfa" />

Then we save it as m1 and ask for summary:
<img width="492" height="172" alt="image" src="https://github.com/user-attachments/assets/a857608c-0652-48ec-a006-58d3673da37f" />

So this is our R code without the target package.
Now I will show what it likes using target package.

<img width="584" height="216" alt="image" src="https://github.com/user-attachments/assets/f2900ffc-dccd-46f7-be27-f037cdc74472" />

So we first load target package:
library(targets)

<img width="584" height="216" alt="image" src="https://github.com/user-attachments/assets/dd0a1034-0af6-4680-a66d-1607a091c7f7" />

<img width="1712" height="886" alt="image" src="https://github.com/user-attachments/assets/487de864-a9db-4b30-93cb-cb343af9804c" />

<img width="1348" height="1098" alt="image" src="https://github.com/user-attachments/assets/a115bd57-1489-4feb-a5eb-f184250485fb" />

<img width="1420" height="888" alt="image" src="https://github.com/user-attachments/assets/38f09a88-e8b1-416e-b1e6-a1af70ce7d0b" />

<img width="1238" height="908" alt="image" src="https://github.com/user-attachments/assets/cc75c10c-377e-4678-97d5-2b9f1071a8fb" />

<img width="1388" height="762" alt="image" src="https://github.com/user-attachments/assets/7c1601ca-eb5f-4f33-b09f-2cadc45abc10" />

```r
install.packages("usethis")
library(usethis)
use_targets()

```
<img width="1200" height="896" alt="image" src="https://github.com/user-attachments/assets/25d4d9e2-c8c6-41ed-aa21-a1c088d9e8be" />

# Back to tutorial
It has created three files:

<img width="582" height="248" alt="image" src="https://github.com/user-attachments/assets/b2d66cb1-8b1b-4055-8389-9971058b0f18" />

Then it needs to follow the following steps:

<img width="856" height="560" alt="image" src="https://github.com/user-attachments/assets/79d96d00-8cba-4eda-9f30-de085aac682a" />
Now we need to put our requirement in the created template by use_targets.
First needs to load targets library. 

Then sets some targets options including what packages are required to run the codes.

In this case these are the tidyverse package, Janitor package. 

<img width="954" height="254" alt="image" src="https://github.com/user-attachments/assets/ba8dbe5e-5a87-4550-bd6b-a81e9adfa5bf" />

Then we have parallel computing option--we leave it as it is.

Then we have tar_source

<img width="776" height="76" alt="image" src="https://github.com/user-attachments/assets/ea53a432-e0a8-45bb-899f-1ea4a61b6ff8" />

We need to install Janitor and Tidyverse. We don't need to do anything with the following lines:

<img width="904" height="184" alt="image" src="https://github.com/user-attachments/assets/dea243a8-2239-456d-b8e8-839ae12a5864" />

Leave them alone at the moment. I am just explaining the automatically generated codes. 

<img width="756" height="146" alt="image" src="https://github.com/user-attachments/assets/0b34fcd1-ec20-4e89-91e9-46f6a91a8aeb" />

tar_source function is going to load all the R 

<img width="1650" height="756" alt="image" src="https://github.com/user-attachments/assets/d229bb70-53c1-4ae7-b4ea-92f4a2967834" />

<img width="1712" height="854" alt="image" src="https://github.com/user-attachments/assets/cf88374f-d036-43e3-a7f2-5387171d9c38" />

<img width="992" height="270" alt="image" src="https://github.com/user-attachments/assets/d4607cf4-b0c7-45d9-9695-8a85a2086671" />

```r
project/
   _targets.R
   R/
      load_data.R
      clean_data.R
      model_estimation.R

```
<img width="472" height="132" alt="image" src="https://github.com/user-attachments/assets/1f25feee-2027-4fcb-a8fe-a347bcbaffbc" />

```r
library(targets)
tar_option_set(packages = "tidyverse")

# Load all R files inside the R/ directory
tar_source("R")

list(
  tar_target(raw, load_data()),
  tar_target(clean, clean_data(raw)),
  tar_target(model, model_estimation(clean))
)

```
<img width="724" height="232" alt="image" src="https://github.com/user-attachments/assets/38e5374c-a918-4cff-b1d8-88882efe1c28" />

```r
clean_iris <- function(data) {
  data[data$Species != "setosa", ]
}

model_iris <- function(data) {
  lm(Sepal.Length ~ Sepal.Width + Petal.Length, data = data)
}

```
<img width="420" height="142" alt="image" src="https://github.com/user-attachments/assets/97946a54-0137-4694-9c71-26c755136481" />

```r
library(targets)

tar_source("R")   # Load all helper functions automatically

list(
  tar_target(data, iris),
  tar_target(clean, clean_iris(data)),
  tar_target(model, model_iris(clean))
)

```
<img width="448" height="106" alt="image" src="https://github.com/user-attachments/assets/2d2ef1eb-bc7a-40fa-b58e-3ce34da1209c" />

```r
tar_make()

```

<img width="1662" height="824" alt="image" src="https://github.com/user-attachments/assets/35b123fd-eb93-41e4-971b-01230b0e8bd9" />

Then define target which is like a step:

<img width="750" height="110" alt="image" src="https://github.com/user-attachments/assets/3163f35e-af07-4a17-84fc-42351431d937" />

First we define datafile

<img width="1546" height="752" alt="image" src="https://github.com/user-attachments/assets/d7751a74-8570-4049-b1b0-69567e8215f9" />
<img width="1680" height="664" alt="image" src="https://github.com/user-attachments/assets/6916fb79-1001-44a6-801f-fe0cf1e7c6b3" />
<img width="1596" height="550" alt="image" src="https://github.com/user-attachments/assets/48313f10-238a-4268-a7e4-d8d81dbde460" />

<img width="1924" height="1006" alt="image" src="https://github.com/user-attachments/assets/e4da8085-e3e6-40e3-b202-a05c8250386a" />

<img width="1812" height="732" alt="image" src="https://github.com/user-attachments/assets/d4f826b3-0116-4e08-8676-fd2b11c69c5b" />

<img width="1442" height="646" alt="image" src="https://github.com/user-attachments/assets/c5aa59fc-84e9-4391-adc4-66caadb2d24c" />

<img width="1472" height="786" alt="image" src="https://github.com/user-attachments/assets/f0c69de9-1b8e-42e4-8231-b431efc85a18" />

<img width="1648" height="636" alt="image" src="https://github.com/user-attachments/assets/28107c5a-514d-47a7-afec-699d982d213d" />

<img width="1730" height="842" alt="image" src="https://github.com/user-attachments/assets/9289bc3c-b377-419e-bd67-151a1612006a" />

<img width="1276" height="890" alt="image" src="https://github.com/user-attachments/assets/a6120648-706c-4142-bd5e-00e983d9805b" />
<img width="1434" height="766" alt="image" src="https://github.com/user-attachments/assets/dedcb7e7-6ff5-437a-9d8b-3953fe2adf50" />

Now all our function is listed here in the target:

<img width="912" height="228" alt="image" src="https://github.com/user-attachments/assets/1c7b790b-81d5-4d3b-bed8-b306834c13ad" />

<img width="1638" height="278" alt="image" src="https://github.com/user-attachments/assets/542943c9-8c99-4102-9784-d7736e47b732" />

```r
list(
  tar_target(file, "data/penguins_raw.csv", format = "file"),
  tar_target(data, get_data(file)),
  tar_target(lm_full,  fit_lm_full(data)),
  tar_target(lm_noint, fit_lm_noint(data))
)

```

<img width="664" height="166" alt="image" src="https://github.com/user-attachments/assets/24f1e6cd-3c03-45a2-a7e8-e642e7ad8af0" />

```r
tar_target(data, get_data(file)),

```

<img width="1390" height="376" alt="image" src="https://github.com/user-attachments/assets/a388cc0e-c936-4ff5-9825-13bebb42445a" />

```r
tar_target(file, "data/penguins_raw.csv", format = "file")

```

<img width="1478" height="196" alt="image" src="https://github.com/user-attachments/assets/21d46bf3-c0ba-435d-bbf0-0507bbdaa17b" />

```r
get_data <- function(path) {
  readr::read_csv(path)
}

```

<img width="1534" height="504" alt="image" src="https://github.com/user-attachments/assets/e0cf26e6-879f-407d-8743-5c4f50f70750" />

```r
tar_target(lm_noint, fit_lm_noint(data))

```

<img width="1528" height="364" alt="image" src="https://github.com/user-attachments/assets/bba71893-2f88-4729-98d5-8a92ce1c5a0f" />


```r
fit_lm_noint <- function(df) {
  lm(body_mass_g ~ bill_length_mm + bill_depth_mm + flipper_length_mm - 1,
     data = df)
}

```

<img width="1642" height="822" alt="image" src="https://github.com/user-attachments/assets/f1ec7420-4c38-48f1-841e-8e4bee82519f" />

<img width="1476" height="964" alt="image" src="https://github.com/user-attachments/assets/9a5d89ce-bd2e-4734-9e9c-325e89f3db53" />

<img width="1448" height="764" alt="image" src="https://github.com/user-attachments/assets/d75b2c5e-264d-4ebd-a1d4-7ecd77fb42b2" />

<img width="1378" height="1052" alt="image" src="https://github.com/user-attachments/assets/f5cd7af0-8693-491b-9535-7ba6cbc2d316" />

<img width="1588" height="786" alt="image" src="https://github.com/user-attachments/assets/46d78537-84e5-4a74-94cf-54a402405bba" />

<img width="1306" height="912" alt="image" src="https://github.com/user-attachments/assets/59e57621-a9fc-4a44-a6fa-0ad714ad6857" />

<img width="1692" height="508" alt="image" src="https://github.com/user-attachments/assets/48a04565-052c-434e-9372-662c222e76f6" />

<img width="1974" height="670" alt="image" src="https://github.com/user-attachments/assets/c9204f27-05c8-444e-892c-59f58ea6b6f7" />

The following graph shows how steps and functions are related. Here functions are triangles and steps (called tragets) are circles. So these finds out relationships between steps and functions based on the code you written, not based on the order you use in the code. For example if I write one function befor another as below. still the dependency will be the same:

<img width="2004" height="602" alt="image" src="https://github.com/user-attachments/assets/589b7c66-f894-4521-a33f-5ef5f64cdca4" />
 If we run tar undersore make, it will run all those targets:

<img width="1048" height="544" alt="image" src="https://github.com/user-attachments/assets/152c2ef1-e47c-48de-bdba-c9dbeeaa3e23" />

What happen if I change something, let's say I changed something about data wrangling ...let's just comment this line out, what will happen:

<img width="922" height="306" alt="image" src="https://github.com/user-attachments/assets/806302b7-f9ed-496f-9a94-1808172b7b3f" />
 If we run tar_make, it will automatically detect that that step is out of date. Since that function/step is out of date, all downstream functions/steps are also out of date. 
So now if we run tar_make if will skip the outdated target and run other targets. 
<img width="1720" height="1008" alt="image" src="https://github.com/user-attachments/assets/a2e97625-10de-41a7-9692-badc34c404ae" />
<img width="1966" height="1036" alt="image" src="https://github.com/user-attachments/assets/9f216a78-9ccf-4e3d-ba6f-d603e146b1c7" />
In the graph sky colours are out of dated functions or steps. So if the commented out function/step is outdated--all other function/steps that required outdated function are also dated and all downstream functions are also outdated.
Now let's see another example, if we add a new variable in the following model:
<img width="780" height="608" alt="image" src="https://github.com/user-attachments/assets/ef25d1a2-3914-4dcd-a069-c6314344aeb5" />
The same thing will happen it will skip the outdated one. So the benefit is it will skip the stumbling blocks--so it is super useful for those two situations I described earlier: 1) track all relationships automatically and it will only take care of running the steps/functions that needs to be rerun.

Time:26:07