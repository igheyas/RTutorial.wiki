<img width="1390" height="330" alt="image" src="https://github.com/user-attachments/assets/2b26d038-11d8-432c-90b1-72461d418292" />

```r
install.packages("tidyverse")

```
<img width="1268" height="684" alt="image" src="https://github.com/user-attachments/assets/3c17b632-33a3-4761-800f-d602a99c3b76" />

<img width="1502" height="496" alt="image" src="https://github.com/user-attachments/assets/2b57d5b9-7799-4511-b619-853163136a81" />

```r
library(lubridate)

```

<img width="1316" height="698" alt="image" src="https://github.com/user-attachments/assets/446f3a84-517c-48d6-a18f-9f32cd7a6d56" />

```r
x <- ymd("2024-01-10")

```

<img width="544" height="146" alt="image" src="https://github.com/user-attachments/assets/df66ef5b-082e-48d4-a3e3-38c8655d6fb7" />

<img width="278" height="108" alt="image" src="https://github.com/user-attachments/assets/dd65696d-1556-4092-88ad-61f373c740d8" />

```r
d <- dmy("05-03-2024")

```

<img width="666" height="134" alt="image" src="https://github.com/user-attachments/assets/e2ebe2a2-45e2-4fbe-90a3-bdfffffa4136" />


```r
year(x)
month(x)
day(x)
weekday <- wday(x, label = TRUE)  # Mon, Tue, Wed...

```

<img width="860" height="160" alt="image" src="https://github.com/user-attachments/assets/f8240ad9-8cb5-4e0a-b60e-47e38773e9b0" />
