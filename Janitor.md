<img width="1256" height="324" alt="image" src="https://github.com/user-attachments/assets/08677f1f-6c60-405b-a562-2425e3b7b214" />

```r
install.packages("janitor")
library(janitor)

```

<img width="798" height="362" alt="image" src="https://github.com/user-attachments/assets/90ae71d4-804a-4343-9887-a2a41f8c2cf4" />

<img width="1406" height="772" alt="image" src="https://github.com/user-attachments/assets/b768f080-bbd5-4d6b-80bc-a4e9a417c4ec" />

```r
df <- janitor::clean_names(df)

```

<img width="1332" height="286" alt="image" src="https://github.com/user-attachments/assets/3660c96d-3a3d-4351-86f0-c109d75e3560" />


```r
df %>% remove_empty("rows")
df %>% remove_empty("cols")
```

<img width="816" height="124" alt="image" src="https://github.com/user-attachments/assets/523e36d4-c4af-4af8-921a-04cf4153fb5b" />

```r
df %>% get_dupes(name)

```

<img width="964" height="320" alt="image" src="https://github.com/user-attachments/assets/6dbd303c-fdbe-4163-b42e-0360aa088f60" />

```r
table(df$gender)

```

<img width="360" height="94" alt="image" src="https://github.com/user-attachments/assets/7f83281e-a689-45bc-94f0-a283f2b68007" />

```r
df %>% tabyl(gender)

```
<img width="1554" height="616" alt="image" src="https://github.com/user-attachments/assets/d2249851-31e4-489f-93dc-ce6434e131b1" />

```r
df %>% 
  tabyl(gender) %>%
  adorn_percentages("col") %>%
  adorn_rounding(2) %>%
  adorn_totals("row")

```

<img width="1290" height="790" alt="image" src="https://github.com/user-attachments/assets/a1fa55c5-783d-40e3-b556-437d7657504e" />

<img width="1034" height="410" alt="image" src="https://github.com/user-attachments/assets/26adeab7-d0dc-4376-99c1-7973750a44ef" />


<img width="1128" height="150" alt="image" src="https://github.com/user-attachments/assets/a61b325c-0266-4f6f-a267-634d3ef80e8c" />

```r
df <- janitor::clean_names(df)

```

<img width="1170" height="896" alt="image" src="https://github.com/user-attachments/assets/5ab1e4db-0d12-466c-bdff-c4af83f7c612" />

```r
df <- read_excel("employee.xlsx")

```

<img width="572" height="186" alt="image" src="https://github.com/user-attachments/assets/4f7bb632-de6d-435a-bac0-1befbce082f2" />

```r
df <- janitor::clean_names(df)

```

<img width="1492" height="468" alt="image" src="https://github.com/user-attachments/assets/e40c8c38-d21c-454d-ad41-996757fe97ca" />

```r
df <- tibble(
  "Employee Name" = c("Alice", "Bob"),
  "Total Sales (£)" = c(2000, 3500)
)

```

<img width="554" height="142" alt="image" src="https://github.com/user-attachments/assets/7b684195-e6b7-466a-9201-b1108cd5dfaf" />

```r
df <- janitor::clean_names(df)

```
<img width="1262" height="656" alt="image" src="https://github.com/user-attachments/assets/81a7eb55-7873-438f-be2b-e38f987318d2" />

```r
employee_data <- read_excel("employees.xlsx")

```

<img width="448" height="118" alt="image" src="https://github.com/user-attachments/assets/625f2e23-621d-48ee-944e-c4c10a95ea95" />

```r
employee_data <- janitor::clean_names(employee_data)

```
<img width="1244" height="488" alt="image" src="https://github.com/user-attachments/assets/88cf3c88-771c-4daf-8513-e7675cdfc3f6" />
