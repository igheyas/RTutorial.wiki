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
