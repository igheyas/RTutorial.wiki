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


````r
df %>% remove_empty("rows")
df %>% remove_empty("cols")

```

<img width="900" height="170" alt="image" src="https://github.com/user-attachments/assets/30971e73-6dc1-482e-857f-6200c64466c6" />

```r
df %>% get_dupes(name)

```

<img width="916" height="304" alt="image" src="https://github.com/user-attachments/assets/cbe43d7c-4719-4b3b-b169-f8c0d3d49ea0" />

```r
table(df$gender)

```

<img width="496" height="104" alt="image" src="https://github.com/user-attachments/assets/36f65893-a84f-4ea8-9036-dd1c1139145c" />

```r
df %>% tabyl(gender)

```

<img width="1584" height="636" alt="image" src="https://github.com/user-attachments/assets/f70ec7fb-1f32-428f-adf4-ba6d49250a4e" />

```r
df %>% 
  tabyl(gender) %>%
  adorn_percentages("col") %>%
  adorn_rounding(2) %>%
  adorn_totals("row")

```
<img width="1182" height="804" alt="image" src="https://github.com/user-attachments/assets/b4284df1-2e2f-4cab-abbe-2527663e0819" />

<img width="1022" height="432" alt="image" src="https://github.com/user-attachments/assets/ae80fbeb-331f-4644-89a7-9ed34fb7ffee" />

<img width="956" height="482" alt="image" src="https://github.com/user-attachments/assets/d308e7b0-3c04-4d38-aac3-31ecf2316c79" />

<img width="944" height="196" alt="image" src="https://github.com/user-attachments/assets/7c0112d0-f585-4e07-95e0-528b4ceaa787" />

```r
df <- janitor::clean_names(df)

```

<img width="1064" height="922" alt="image" src="https://github.com/user-attachments/assets/52b1ebda-9a61-4f8d-a7a9-26c5487faad2" />

```r
df <- read_excel("employee.xlsx")

```

<img width="574" height="198" alt="image" src="https://github.com/user-attachments/assets/b3621fa8-d81d-4020-a10b-1019f434297a" />

```r
df <- janitor::clean_names(df)

```

<img width="1530" height="480" alt="image" src="https://github.com/user-attachments/assets/70086c63-4c77-4dcb-bbd5-67ebb3f644f0" />

```r
df <- tibble(
  "Employee Name" = c("Alice", "Bob"),
  "Total Sales (£)" = c(2000, 3500)
)

```

<img width="538" height="116" alt="image" src="https://github.com/user-attachments/assets/49eb0719-4c53-46e8-ad01-31d5f604a634" />

```r
df <- janitor::clean_names(df)

```

<img width="1342" height="628" alt="image" src="https://github.com/user-attachments/assets/53533584-9cd1-412f-9a1f-3052fec29283" />

```r
employee_data <- read_excel("employees.xlsx")

```

<img width="510" height="100" alt="image" src="https://github.com/user-attachments/assets/8e74469e-ce08-4915-ade9-ceca1ad22d3d" />

```r
employee_data <- janitor::clean_names(employee_data)

```

<img width="1180" height="502" alt="image" src="https://github.com/user-attachments/assets/f178064c-933c-4230-b56c-d3e320c41443" />
