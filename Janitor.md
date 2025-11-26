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

