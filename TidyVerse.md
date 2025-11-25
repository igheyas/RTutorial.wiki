<img width="1576" height="828" alt="image" src="https://github.com/user-attachments/assets/6f5605f6-0261-4c04-90d1-57c05efa0b85" />
<img width="1262" height="764" alt="image" src="https://github.com/user-attachments/assets/b56a5a40-031d-4ecb-80db-4899fa80488f" />
<img width="1316" height="718" alt="image" src="https://github.com/user-attachments/assets/61e9519e-110b-4d7b-9e2c-334bd0f3282b" />
<img width="1370" height="900" alt="image" src="https://github.com/user-attachments/assets/339f03b0-f806-4629-ab7d-c0ba2f743e3e" />
<img width="924" height="504" alt="image" src="https://github.com/user-attachments/assets/c5063842-8d65-4d09-9fc6-18324d0e4b44" />
<img width="1398" height="780" alt="image" src="https://github.com/user-attachments/assets/77fcebe9-52aa-490d-bd00-c84ce0dd7bad" />
<img width="1350" height="684" alt="image" src="https://github.com/user-attachments/assets/f40314c6-d02d-41e6-ae04-89f249ea08bc" />
<img width="1252" height="610" alt="image" src="https://github.com/user-attachments/assets/b8f851e1-c540-4a5f-b433-f98571264d02" />
<img width="1444" height="866" alt="image" src="https://github.com/user-attachments/assets/6d0197d1-695e-453b-a84c-d1999b739cc3" />
<img width="1616" height="706" alt="image" src="https://github.com/user-attachments/assets/557db278-ad5d-45e7-8b82-6c67d1272a96" />
<img width="1632" height="1026" alt="image" src="https://github.com/user-attachments/assets/a47258f2-2c8a-468b-b0b6-0eb51d7001a4" />

```r
install.packages("tidyverse")
```

```r
library(tidyverse)

data(diamonds)
class(diamonds)

```
<img width="814" height="88" alt="image" src="https://github.com/user-attachments/assets/f1d54d00-ec63-4a86-a356-6d7a5ed076d5" />

<img width="1010" height="604" alt="image" src="https://github.com/user-attachments/assets/c07adabd-6f22-4b90-9c85-c055eb782368" />

<img width="1028" height="254" alt="image" src="https://github.com/user-attachments/assets/692b7d31-074d-40ce-80b8-512c338d555d" />

```r
head(diamonds)
```
<img width="1322" height="382" alt="image" src="https://github.com/user-attachments/assets/5eb964c2-8f87-4804-92e4-f236c5268e05" />
<img width="764" height="274" alt="image" src="https://github.com/user-attachments/assets/050d0b05-67b5-45d1-add4-41f0aaf6e52b" />

```r
glimpse(diamonds)
```
It shows:
<img width="1494" height="478" alt="image" src="https://github.com/user-attachments/assets/375f55b1-bec3-4fb5-8efa-0c7b9078d866" />
<img width="896" height="418" alt="image" src="https://github.com/user-attachments/assets/fd3c64e8-a39c-4283-9279-7ca7d08a2bfd" />
<img width="804" height="368" alt="image" src="https://github.com/user-attachments/assets/ea9c49df-ea2b-43a6-b62f-5c40163b4715" />

```r
iris$Sepal.Length
```

<img width="1532" height="308" alt="image" src="https://github.com/user-attachments/assets/5f6fae00-24ae-4d51-b8ec-2954269cf387" />

We are using diamonds or iris dataset:
<img width="902" height="698" alt="image" src="https://github.com/user-attachments/assets/851523fa-5c3d-47dd-a5ca-d784d3a50766" />
<img width="1482" height="366" alt="image" src="https://github.com/user-attachments/assets/a76b0c8b-7082-4733-a4c4-a98e3f6ffc57" />

<img width="1374" height="636" alt="image" src="https://github.com/user-attachments/assets/2fe113f9-c090-4f37-856d-37dfda1ff080" />
<img width="506" height="520" alt="image" src="https://github.com/user-attachments/assets/b6311fec-26c6-4c08-8b0f-c5367132f241" />

<img width="1798" height="1092" alt="image" src="https://github.com/user-attachments/assets/63d02c6b-dd34-46d9-944b-be3cc84f56c8" />
<img width="1060" height="850" alt="image" src="https://github.com/user-attachments/assets/c73d2ee7-42ef-4f9c-90e9-50e5348530e0" />
<img width="1366" height="548" alt="image" src="https://github.com/user-attachments/assets/4aeea363-07ec-483c-99c3-6041f4be20a1" />

## 2nd Module

<img width="1670" height="970" alt="image" src="https://github.com/user-attachments/assets/afdefe8f-a74a-45a2-9bf3-26841c72f012" />

```r
object %>%
  function1() %>%
  function2() %>%
  function3()

```

here  %>% -- what come before first % will be act as input and what comes after %

<img width="1066" height="688" alt="image" src="https://github.com/user-attachments/assets/11eea384-fd26-494a-9f55-fa9604dbf73a" />

To download diamonds:
```r
library(readxl)
library(dplyr)

library(ggplot2)

data(diamonds)
```
library(dplyr)---will required for using %>% and ggplot2 will be required to download diamonds data

```r
diamonds %>%
  filter(carat > 0.11) %>%
  arrange(desc(price))
```

This gives:
<img width="1358" height="526" alt="image" src="https://github.com/user-attachments/assets/97c59946-9bed-4b09-b581-2436b637336c" />

<img width="1364" height="428" alt="image" src="https://github.com/user-attachments/assets/5e33d5bf-bd37-4400-a8e8-8820c244e0b2" />

<img width="1010" height="526" alt="image" src="https://github.com/user-attachments/assets/b1df93fb-9ca8-435a-be1b-393e671e6b35" />

```r
arrange(
  filter(diamonds, carat > 2),
  desc(price)
)

```

This will show:
<img width="1288" height="554" alt="image" src="https://github.com/user-attachments/assets/f76b623e-b239-435d-927a-f594e7088efc" />

<img width="1356" height="784" alt="image" src="https://github.com/user-attachments/assets/69bc6183-e991-4980-ae37-45790c6a5018" />

```r
diamonds %>% filter(cut == "Ideal")

```

This yields:

<img width="1182" height="538" alt="image" src="https://github.com/user-attachments/assets/b7037844-1b44-48f5-9ff8-f36e2699a9d0" />

```r
filter(diamonds, cut == "Ideal")
```

This yields:
<img width="1190" height="512" alt="image" src="https://github.com/user-attachments/assets/6e79e632-83d6-4e25-a364-e56a8188cd71" />


<img width="1434" height="1072" alt="image" src="https://github.com/user-attachments/assets/908d1f7a-5439-4d68-9f43-f06af351cab2" />


```r
diamonds %>%
  filter(color == "E") %>%          # keep E colour only
  mutate(price_per_carat = price / carat) %>%   # create new column
  group_by(cut) %>%                 # group by cut
  summarise(mean_ppc = mean(price_per_carat))    # summarise

```

This gives:

<img width="1330" height="452" alt="image" src="https://github.com/user-attachments/assets/ff389fe3-1fec-4117-ab8b-faff9bd4b214" />

<img width="1174" height="1130" alt="image" src="https://github.com/user-attachments/assets/2b71c71c-26d8-47fa-99a4-cb23e04819e5" />

<img width="778" height="158" alt="image" src="https://github.com/user-attachments/assets/46e4a89a-353e-4d2b-a513-ffea0626b3be" />

```r
diamonds %>%
  select(carat, price) %>%
  cor(.)

```

<img width="530" height="304" alt="image" src="https://github.com/user-attachments/assets/208b6194-858e-4d64-8c64-db8617989c20" />


```r
cor(select(diamonds, carat, price))
```

<img width="718" height="188" alt="image" src="https://github.com/user-attachments/assets/e46316d9-9b6b-49e3-b24b-5d8bc42df51a" />

<img width="1350" height="828" alt="image" src="https://github.com/user-attachments/assets/8a651d01-ce88-4971-bb56-99c831175c99" />

```r
diamonds |>
  filter(carat > 1)

```
It shows:

<img width="602" height="98" alt="image" src="https://github.com/user-attachments/assets/eec1cccf-c9c5-49c9-b017-49c714805ad0" />

```r
diamonds |>
  filter(carat > 1)

```
<img width="1444" height="492" alt="image" src="https://github.com/user-attachments/assets/4fd49f1e-a5db-4287-8468-eb35cf7c331d" />
<img width="1168" height="928" alt="image" src="https://github.com/user-attachments/assets/680bdece-39ce-4553-9706-7ea2ac60fa8c" />

<img width="1198" height="1170" alt="image" src="https://github.com/user-attachments/assets/09a1ba71-25bc-45c9-bf9f-54a9678009b3" />
<img width="1640" height="908" alt="image" src="https://github.com/user-attachments/assets/5bec8b3d-f898-418e-9e25-c3cd66879d1d" />

<img width="1182" height="542" alt="image" src="https://github.com/user-attachments/assets/fdba63c8-6f23-4721-8b9d-71dbb79275c4" />
<img width="1476" height="974" alt="image" src="https://github.com/user-attachments/assets/0ead44b0-5f2d-49ec-a764-77e8c3f48b90" />
<img width="1552" height="1164" alt="image" src="https://github.com/user-attachments/assets/fb6cd905-6f2a-4aa6-b752-c9e9636265d6" />

<img width="1602" height="948" alt="image" src="https://github.com/user-attachments/assets/de14647e-50df-4b7c-aaac-a32a8019e897" />
<img width="1612" height="230" alt="image" src="https://github.com/user-attachments/assets/7d45bf3c-ef8f-482a-bed5-b3dc2436a4d5" />

```r
arrange(
  filter(diamonds, carat > 2),
  desc(price)
)

```
<img width="272" height="96" alt="image" src="https://github.com/user-attachments/assets/0de5d430-4882-47cb-84ed-7fa9f6356d87" />

```r
diamonds %>%
  filter(carat > 2) %>%
  arrange(desc(price))

```
<img width="970" height="1048" alt="image" src="https://github.com/user-attachments/assets/e5cb99fd-b360-4fb4-b8c7-f9510e7742c2" />

<img width="1408" height="220" alt="image" src="https://github.com/user-attachments/assets/aa9b376d-bb84-44ef-b35d-7371a49c3202" />

```r
diamonds %>% filter(carat > 2)

```
<img width="348" height="116" alt="image" src="https://github.com/user-attachments/assets/f1709a1f-795f-4bd7-884a-181ad5c459e4" />

```r
filter(diamonds, carat > 2)

```

<img width="1110" height="142" alt="image" src="https://github.com/user-attachments/assets/314a4e81-f5f0-41d8-88da-1edf13e37104" />

```r
diamonds %>%
  filter(cut == "Ideal") %>%
  select(carat, price, color)

```
<img width="1466" height="506" alt="image" src="https://github.com/user-attachments/assets/34759d1a-e689-435f-96ec-f8f97e10626e" />

```r
diamonds %>%
  filter(carat > 1) %>%                    # keep larger stones
  mutate(ppc = price / carat) %>%          # new variable price per carat
  group_by(color) %>%                      # group by colour
  summarise(mean_ppc = mean(ppc)) %>%      # average price per carat
  arrange(desc(mean_ppc))                  # rank highest to lowest

```
<img width="1676" height="862" alt="image" src="https://github.com/user-attachments/assets/2ca04fab-ad10-4b95-bc4b-6631f5b1ceb7" />

```r
diamonds %>%
  select(carat, price) %>%
  cor()

```

<img width="1060" height="214" alt="image" src="https://github.com/user-attachments/assets/f6e071f3-784e-42f7-9682-a48a95959adf" />

```r
diamonds %>%
  select(carat, price) %>%
  summary(.)

```

<img width="1798" height="924" alt="image" src="https://github.com/user-attachments/assets/7876c59f-5752-4321-b7a7-94fbd13b71c6" />

<img width="1370" height="1012" alt="image" src="https://github.com/user-attachments/assets/0f6fbad5-fccf-4f8c-8da4-84e0372ca45b" />

<img width="1246" height="836" alt="image" src="https://github.com/user-attachments/assets/4b5685c0-0baa-45e7-90c3-f7fd1d883911" />

<img width="1036" height="438" alt="image" src="https://github.com/user-attachments/assets/0c9fa585-49cb-40b0-8e42-7f0777d46902" />

```r
diamonds %>%
  filter(cut == "Ideal") %>%
  arrange(desc(price)) %>%
  select(carat, price, color, clarity) %>%
  head(5)

```

<img width="846" height="424" alt="image" src="https://github.com/user-attachments/assets/805cf3a0-e1b9-45ba-ada3-b02fe53fa478" />

```r
cor(diamonds[, c("carat", "price")])

```
<img width="364" height="116" alt="image" src="https://github.com/user-attachments/assets/9ad34af0-a0ea-4837-9b41-e2fcf4285de2" />

```r
diamonds %>%
  select(carat, price) %>%
  cor()

```
<img width="930" height="252" alt="image" src="https://github.com/user-attachments/assets/39f814e6-6606-401b-85c2-0c7b3bb9333a" />

```r
cor(.)

```
<img width="1198" height="994" alt="image" src="https://github.com/user-attachments/assets/47d4a415-e1d4-4af2-97b2-e010f8be3344" />

```r
diamonds %>% filter(carat > 2)

```

<img width="482" height="96" alt="image" src="https://github.com/user-attachments/assets/d9670a8c-4e45-44ed-a3f6-36fb4c629de8" />

```r
diamonds %>% filter(carat > 1, price > 5000)

```

<img width="320" height="88" alt="image" src="https://github.com/user-attachments/assets/ec2b7c61-336e-420d-9012-710300196a82" />

```r
diamonds %>% filter(color == "E" | color == "F")

```
<img width="372" height="96" alt="image" src="https://github.com/user-attachments/assets/6d4a8e07-3048-401e-9e14-04aa27a585db" />

```r
diamonds %>% filter(color %in% c("D", "E", "F"))

```

<img width="1024" height="212" alt="image" src="https://github.com/user-attachments/assets/7ab9b1f8-0eee-49aa-a19e-c3ee603f9794" />

```r
diamonds %>% select(carat, price, color)

```
<img width="330" height="86" alt="image" src="https://github.com/user-attachments/assets/29721a6a-5c1b-4268-95cc-521e4eb1fc60" />

```r
diamonds %>% select(-price, -x, -y, -z)

```

<img width="524" height="98" alt="image" src="https://github.com/user-attachments/assets/45189447-6a89-4d3d-82b1-2961ed71007f" />


```r
diamonds %>% select(starts_with("c"))
diamonds %>% select(ends_with("t"))

```

<img width="1056" height="202" alt="image" src="https://github.com/user-attachments/assets/d3615161-10e1-42ca-9e6b-47dbe50efc5b" />

```r
diamonds %>%
  mutate(price_per_carat = price / carat)

```

<img width="548" height="110" alt="image" src="https://github.com/user-attachments/assets/14af51f9-7ca0-4e59-bec0-3b300f3aea48" />

```r
diamonds %>%
  mutate(price = price / 1000)   # convert to thousands

```
<img width="494" height="118" alt="image" src="https://github.com/user-attachments/assets/c741aee4-97a4-41a9-a334-113be65c0023" />

```r
diamonds %>%
  mutate(
    ppc = price / carat,
    log_price = log(price)
  )

```
<img width="758" height="170" alt="image" src="https://github.com/user-attachments/assets/402ce6ee-787e-4e72-b02a-e9ed6a0b95d0" />

```r
diamonds %>% arrange(price)

```

<img width="412" height="108" alt="image" src="https://github.com/user-attachments/assets/0ad2a887-3652-41f4-a1d9-7e6c0de145b3" />

```r
diamonds %>% arrange(desc(price))

```

<img width="484" height="76" alt="image" src="https://github.com/user-attachments/assets/14f52314-3b85-4953-a14b-7a01dadb7900" />

```r
diamonds %>% arrange(cut, desc(price))

```

<img width="1088" height="198" alt="image" src="https://github.com/user-attachments/assets/f47e54c2-2509-44ff-b1fa-a99879fec041" />

```r
diamonds %>% summarise(mean_price = mean(price))

```

<img width="414" height="100" alt="image" src="https://github.com/user-attachments/assets/11e8ef01-2166-41e6-a2c1-767dcbb45653" />


```r
diamonds %>%
  summarise(
    mean_price = mean(price),
    max_carat = max(carat)
  )

```
<img width="1158" height="232" alt="image" src="https://github.com/user-attachments/assets/fd5b067a-e841-4fce-bc15-0ae56908f396" />


```r
diamonds %>%
  group_by(color) %>%
  summarise(mean_price = mean(price))

```

<img width="478" height="102" alt="image" src="https://github.com/user-attachments/assets/9327c30e-5386-4b3d-aab7-32f1f4607c3e" />

```r
diamonds %>%
  group_by(color, cut) %>%
  summarise(mean_price = mean(price))

```

<img width="414" height="88" alt="image" src="https://github.com/user-attachments/assets/18c2c4d0-965d-4b6c-a9cc-4e3084d42799" />

```r
diamonds %>%
  group_by(color) %>%
  summarise(mean_price = mean(price)) %>%
  arrange(desc(mean_price))

```
<img width="1330" height="192" alt="image" src="https://github.com/user-attachments/assets/53e409ca-faa8-467c-ab47-4260c622ad14" />

```r
diamonds %>%
  filter(carat > 1) %>%
  mutate(ppc = price / carat) %>%
  group_by(cut) %>%
  summarise(mean_ppc = mean(ppc)) %>%
  arrange(desc(mean_ppc))

```

<img width="1250" height="820" alt="image" src="https://github.com/user-attachments/assets/882c1de5-4490-4c05-9590-c8dccb67ab5f" />


```r
diamonds %>%
  filter(cut == "Premium", carat >= 2) %>%
  select(carat, cut, price)

```

<img width="712" height="170" alt="image" src="https://github.com/user-attachments/assets/22a54ce4-e2bd-4d06-b593-5bbb21b34cc5" />

```r
diamonds %>%
  mutate(ppg = price / carat) %>%
  head()

```

<img width="662" height="204" alt="image" src="https://github.com/user-attachments/assets/80461e27-5ffc-41da-b7e0-8927fb923475" />


```r
diamonds %>%
  group_by(color) %>%
  summarise(median_price = median(price))

```

<img width="974" height="380" alt="image" src="https://github.com/user-attachments/assets/92b0d3db-11f9-47ec-866d-8d30ad6d4b8d" />

```r
%in%

```

<img width="982" height="290" alt="image" src="https://github.com/user-attachments/assets/f1c313ab-c933-4c82-b032-fd717617f514" />

```r
diamonds %>% filter(color %in% c("D", "E", "F"))

```
<img width="1434" height="518" alt="image" src="https://github.com/user-attachments/assets/38d20912-aeda-43eb-92aa-7ed815c78ea0" />

```r
c("A", "C", "E") %in% c("C", "E", "F")

```
<img width="1344" height="790" alt="image" src="https://github.com/user-attachments/assets/c2be25bb-ff0a-488f-ab05-fca521344d8c" />

```r
filter(color == "D" | color == "E" | color == "F")

```
<img width="834" height="404" alt="image" src="https://github.com/user-attachments/assets/93e9b78a-9258-4a71-9c43-1a0e7600ecbd" />

```r
filter(color %in% c("D", "E", "F"))

```
<img width="390" height="116" alt="image" src="https://github.com/user-attachments/assets/270b6409-9c8c-4b2d-b9e1-a7bc0b1ccb8a" />

```r
filter(color == "D" | color == "E" | color == "F")

```

<img width="894" height="366" alt="image" src="https://github.com/user-attachments/assets/2a0a5bcc-5cf2-44fa-bc34-4a59db9460df" />

```r
diamonds %>% filter(cut %in% c("Ideal", "Premium"))

```

<img width="458" height="104" alt="image" src="https://github.com/user-attachments/assets/ca29fed9-0e94-4046-9dad-59e95d2d9564" />

```r
diamonds %>% filter(!color %in% c("D", "E"))

```
<img width="1248" height="612" alt="image" src="https://github.com/user-attachments/assets/7f1b33a8-ba4d-40d0-9547-f413390f47a1" />

<img width="1380" height="1030" alt="image" src="https://github.com/user-attachments/assets/f718ad10-14d6-4e5f-8753-8a637e2965fc" />

<img width="1414" height="926" alt="image" src="https://github.com/user-attachments/assets/b97b77e2-da85-4ff9-95ee-206e84f83409" />

<img width="1280" height="554" alt="image" src="https://github.com/user-attachments/assets/a1f9006e-5cee-4e84-a915-8172151b8651" />

<img width="1266" height="1080" alt="image" src="https://github.com/user-attachments/assets/9909a228-57a5-4d01-abde-f2b30f15bbbe" />

<img width="1238" height="1028" alt="image" src="https://github.com/user-attachments/assets/49eee8bb-c89f-47fc-b444-a21f8b74f0b4" />

<img width="1444" height="776" alt="image" src="https://github.com/user-attachments/assets/83222f02-8cd0-4a8f-afe6-465f290d22b9" />

<img width="1576" height="618" alt="image" src="https://github.com/user-attachments/assets/7317fcb8-169a-4301-abe7-99b180eccd2d" />

```r
library(tibble)
students <- tibble(
  name = c("A", "B"),
  math = c(80, 85),
  english = c(70, 60)
)

View(students)
```

<img width="562" height="212" alt="image" src="https://github.com/user-attachments/assets/44c2dcdd-9a05-4a02-a4a4-a9b34fcfdc64" />

<img width="994" height="770" alt="image" src="https://github.com/user-attachments/assets/ee0c71d1-7885-49d6-ba39-2a6e694c1952" />

<img width="1316" height="928" alt="image" src="https://github.com/user-attachments/assets/bdb42880-a1f5-4cfc-b7aa-227fff3009e5" />

<img width="1332" height="1002" alt="image" src="https://github.com/user-attachments/assets/45a08778-1332-4185-a9e2-e6d93460f3b6" />

<img width="1398" height="558" alt="image" src="https://github.com/user-attachments/assets/11cefc5f-3fec-4863-b2a1-d09a6790ac25" />

<img width="1320" height="810" alt="image" src="https://github.com/user-attachments/assets/92d6d90a-2121-4329-877f-7f9186ba49b4" />

<img width="1506" height="994" alt="image" src="https://github.com/user-attachments/assets/e54508c8-d3b6-4e89-a9e4-260ac90d949e" />

<img width="1460" height="970" alt="image" src="https://github.com/user-attachments/assets/5b7db4a3-4611-40e0-b156-7f99271c25ad" />
<img width="1290" height="856" alt="image" src="https://github.com/user-attachments/assets/5eee8d5f-d7e2-499a-a9a3-a8388aaf832c" />
<img width="1396" height="1014" alt="image" src="https://github.com/user-attachments/assets/e3eddbc1-c430-44ad-b1cd-e0b2b0547650" />
<img width="1380" height="966" alt="image" src="https://github.com/user-attachments/assets/26890edb-11aa-4880-aa0e-c5b5216a760c" />
<img width="1378" height="856" alt="image" src="https://github.com/user-attachments/assets/97f0d92e-a7f3-4745-915b-02aa887dbf23" />
<img width="950" height="624" alt="image" src="https://github.com/user-attachments/assets/7536fb58-58e3-4d53-aa6e-2763455431a6" />
<img width="1146" height="1080" alt="image" src="https://github.com/user-attachments/assets/1cc36857-d809-4fc8-8a3c-440079db367b" />
<img width="1128" height="696" alt="image" src="https://github.com/user-attachments/assets/323f19dc-f5a9-4213-b2ce-c1768a6dbeba" />
<img width="994" height="756" alt="image" src="https://github.com/user-attachments/assets/93e94f4d-d726-49a1-a5f0-79d7a576f487" />
<img width="1162" height="454" alt="image" src="https://github.com/user-attachments/assets/a7399fc6-2e7c-4e15-b761-b267651ac28c" />
