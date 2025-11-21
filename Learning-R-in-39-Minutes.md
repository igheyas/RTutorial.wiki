If top left bin is missing in select File> New>RScript

<img width="2004" height="1660" alt="image" src="https://github.com/user-attachments/assets/71b55e6f-0a50-468c-b182-0821b9877bab" />



Source: https://www.youtube.com/watch?v=ZoGISHaZpjo
# Variable: stores temporary values
<img width="1550" height="1708" alt="image" src="https://github.com/user-attachments/assets/41a5b174-8aa8-4687-b343-37ddb476457b" />

<img width="1514" height="1490" alt="image" src="https://github.com/user-attachments/assets/64320442-78ba-4f67-8353-56be1acce81f" />

Every variable is associated with a data type:
<img width="2416" height="540" alt="image" src="https://github.com/user-attachments/assets/963c73ef-5073-4d0f-a9ed-654712ca2602" />

In complex datatype we have two parts: positive parts and imaginary parts: 7+5i ---in this complex number 7 is a positive part and 5i is imaginary part.

Now let's describe a var:
a=22.56
Now you can find what type of variable it is by typing
class(a)

<img width="278" height="78" alt="image" src="https://github.com/user-attachments/assets/0c5c8e65-ea26-4277-b295-87bece8accee" />
To extract a value from a vector--we need index number of the element. In R, index number starts from 1. We have to put the index number inside a square bracket '[]'

<img width="678" height="222" alt="image" src="https://github.com/user-attachments/assets/06858a15-ab43-4c43-bf6a-dd0bc765ecc1" />



<img width="430" height="200" alt="image" src="https://github.com/user-attachments/assets/28bee955-9d4f-4afa-a41b-46bb59f2fd49" />

So class of variable mainly depends on the type of values you stored in it. 

<img width="322" height="132" alt="image" src="https://github.com/user-attachments/assets/e7169dd8-031b-48e1-ab3d-f2289fcf7aa8" />


Remember Logical variable values: TRUE and FALSE--all should be capital letters.

<img width="336" height="106" alt="image" src="https://github.com/user-attachments/assets/81111ac4-7d1d-4cd8-97ce-fdbda703936b" />

Now we will talk about different types of operators:

<img width="2360" height="1054" alt="image" src="https://github.com/user-attachments/assets/94f527b5-8497-4ce9-9bed-a40a81924db0" />

There are various types of operators but we will start with Assignment Operators. With this type of operator, we can assign a value to a variable or to a particular function. 
We can assign value with three ways.
First using = sign.
<img width="236" height="170" alt="image" src="https://github.com/user-attachments/assets/78596aad-dc67-4a16-bf13-3bee90ec01a3" />

Second using '<-' (less than and hyphen) sign: 
<img width="224" height="166" alt="image" src="https://github.com/user-attachments/assets/9b07b686-ad92-43e5-b39e-394f60fdcbbe" />

Third assign operator is '->' (hyphen and then greater than) sign. In this operator the value comes first and then the variable name: 

<img width="276" height="208" alt="image" src="https://github.com/user-attachments/assets/c5f958bd-b548-4e2c-8dcd-7b0dd1fd8fbc" />

After assignment operator we have arithmetic operators (addition, subtraction, multiplication and division)
We will now see the examples of each operator.
For that we will first create two variables:
num1=10
num2=20

<img width="420" height="448" alt="image" src="https://github.com/user-attachments/assets/44066ed1-9dc0-41e7-8318-91acf5f80bc1" />

After arithmetic operators, we have relational operators:
< (less than),> (greater than), == (equal to), != (not equal to) 
<img width="426" height="542" alt="image" src="https://github.com/user-attachments/assets/e2c70201-c95d-435a-8886-40aac0cae1bb" />

Now we can check these relations like the above code.

Now we will work with logical operators:
To work with logical operators we will create two logical variables:
log1=TRUE
log2=FALSE

There are two logical operators: 1) & (and) and 2)!(or)
& operators required two operands to be true. For example:
log1 & log2---this will return TRUE if both variables' values are true otherwise return FALSE.

<img width="490" height="296" alt="image" src="https://github.com/user-attachments/assets/1813a1ed-628a-4122-8625-bdc429016af6" />

In contrast, | --this operator retuns TRUE value if any of the operand's value is TRUE, otherwise return FALSE.

<img width="444" height="410" alt="image" src="https://github.com/user-attachments/assets/6719de84-8f64-4d7d-93b8-92114136771f" />

Now we come to the main part of the R:
<img width="1862" height="1026" alt="image" src="https://github.com/user-attachments/assets/3f3d756d-aab7-4740-9054-6cdce99eb2dd" />

Now we will talk about different types of data structures:

The simplest data structure in R is vector. vector is a linear homogenous data structure. Now it is a linear structure because it has only one row or column and it is homogenous because it can only hold one type of data.
To create a vector, we have to give 'c' --which means combined.
<img width="376" height="110" alt="image" src="https://github.com/user-attachments/assets/a3cf72a9-73b5-4d8f-8838-ad7563b88838" />

if we check class of it to see what type of data it stores:
<img width="290" height="84" alt="image" src="https://github.com/user-attachments/assets/a85c77cc-6f56-44e7-bcd9-4e041b75dc11" />
Now we can create a character vector:
<img width="616" height="126" alt="image" src="https://github.com/user-attachments/assets/5a171347-81b1-43b5-bab4-171e106c2a54" />
<img width="342" height="118" alt="image" src="https://github.com/user-attachments/assets/a9290488-2c21-4e0a-95ec-97342aa871c9" />
Now let's create a logical vector:
<img width="554" height="166" alt="image" src="https://github.com/user-attachments/assets/74d23b6d-5d5f-4da0-9318-ffda833e7131" />
Now let's do something interesting. Create a vector containing both numeric and logical values.

Now let's create a vector with both numeric and logical values
<img width="540" height="192" alt="image" src="https://github.com/user-attachments/assets/31faafad-96ea-45ad-bf81-bf1f4b404007" />

<img width="1286" height="262" alt="image" src="https://github.com/user-attachments/assets/33318311-7c3d-4bce-907e-a86424a3b68d" />

If you see the vector with numeric and logical value has been executed--but R has represented logical values in numbers TRUE=1 and FALSE=0. But it did not execute vector with numeric and character values. Sorry we got error because we wrote 'cc' instead of 'c'
<img width="738" height="152" alt="image" src="https://github.com/user-attachments/assets/d63458e7-6140-4769-924e-0424855ebdee" />
now see that R has considered all values as string or character values. So vector can only take homogenous values.
Just to be sure let's check class and it says character:
<img width="778" height="240" alt="image" src="https://github.com/user-attachments/assets/da8722fc-daeb-4443-8ed4-1a84de145648" />

Now if we put in a vector all types of variable values--all are considered characters:
<img width="948" height="240" alt="image" src="https://github.com/user-attachments/assets/84a00953-beb6-450d-847e-14d1da17699f" />

Now we will try to extract some individual element from this vector. Say we want to extract the second element from the vector:
<img width="786" height="294" alt="image" src="https://github.com/user-attachments/assets/e48d3981-a584-44a0-ab51-8ba8bcd82425" />
To extract a range of values from a vector 
<img width="706" height="392" alt="image" src="https://github.com/user-attachments/assets/59607f09-921d-4e74-b2c6-1218a389db55" />

To extract random values from the vector:
<img width="384" height="162" alt="image" src="https://github.com/user-attachments/assets/e940d449-54d1-4482-ad5b-921075ae4d4b" />

<img width="646" height="242" alt="image" src="https://github.com/user-attachments/assets/fcb17d01-f618-4e07-be34-6e5a7f70e055" />
So linear data structure means when data are present in one dimension and homogenous data structure means when there are only one types of data.

So we will head to the second data structure which is List. List is a non-linear non-homogenous data structure. List can contain numeric value, character value and logical value and it's individual item will retain its data type.  so let's create our first list and give it name l1. to create list we need to use list function like below
l1= list(1,"Rain",TRUE)
<img width="678" height="424" alt="image" src="https://github.com/user-attachments/assets/f051e27c-727a-4dbd-a385-deb5af50bc94" />

If we check class, we get list and when I print l1, we can see all elements have retain its data type.
Now we can check the class of individual element by keeping the index inside the double square bracket:
<img width="568" height="196" alt="image" src="https://github.com/user-attachments/assets/0e9915ca-c108-4e02-bd2c-7bb526a63e2c" />
<img width="326" height="266" alt="image" src="https://github.com/user-attachments/assets/31e79938-5b80-492e-8345-023a147401a0" />
Now let's create another list with three vectors: first vector contain only numeric values, 2nd vector contains only character values and the third vector contains only logical values. so first component is numeric vector, 2nd component is a character vector and the third component is a logical vector:
l2=list(c(1,2,3),c("Runa","Ruma","Munni"),c(TRUE,FALSE,TRUE))
Now let's extract some individual entities (say Munni) from the list l2--so this is the third elements of the second component.
To do that we will have to write the list name:l2 and then double brace--inside which the component number and the another square bracket to put the index of the component:
<img width="1118" height="148" alt="image" src="https://github.com/user-attachments/assets/4b76b3da-d4f7-4d58-bc70-f09d14c19d0a" />

Now we will talk about multi-dimensional data structure--first we will talk about 'Matrix'. Matrix is a two dimensional homogenous data structure consists of rows and columns. 

To create a matrix we will use matrix function:
G=matrix(c(1,2,3,4))
So we have created an one dimensional matrix here
<img width="580" height="322" alt="image" src="https://github.com/user-attachments/assets/560d4808-24f9-4751-a72b-15e9f1dc2263" />

The above is not ideal we want matrix with rows and columns. Now you can convert an one dimensional matrix to a two dimensional matrix in the following way:
```R
G=matrix(c(1,2,3,4,5,6,7,8),nrow=2,ncol=4)
```
<img width="932" height="224" alt="image" src="https://github.com/user-attachments/assets/209337e9-6b17-4e0b-a5e1-bfe5431244cd" />

If you see above--that it is arranged column-wise--that is at first the first column is created, then the second column is created , then the third column is created---now what will happen if we want to create the matrix row wise (that is first first row will be created, then the second row will be created...), to do that we have to set the 'byrow' attribute to zero:

```R
G=matrix(c(1,2,3,4,5,6,7,8),nrow=2,ncol=4,byrow=TRUE)
```

<img width="978" height="230" alt="image" src="https://github.com/user-attachments/assets/46b10aa1-92c2-4e1e-b310-a5b35997e565" />

To extract individual values from the matrix we have to put row index, followed by column index inside the square bracket:
<img width="1082" height="296" alt="image" src="https://github.com/user-attachments/assets/8dbb7698-ce40-4225-9b32-684587890aed" />

Now we will talk about the next type of data structure which is array. Array can be considered as the extension of Matrix. Matrix is a two-dimensional homogenous data structure whereas array is a multi-dimensional homogenous data structure.

```python
v1 <- c(1, 2, 3, 4, 5, 6)
v2 <- c(7, 8, 9, 10, 11, 12)

a1 <- array(c(v1, v2), dim = c(2, 3, 2))
```
In above, we created two numeric vectors and then combined them to create an array. Array is a stack of matrices. dim=c(2,3,2) means create an array that contains two matrices (see the last element) where each matrix with two rows and three columns. 

<img width="808" height="464" alt="image" src="https://github.com/user-attachments/assets/fe5f3136-c4fc-4aa7-bdde-598971cdc019" />

To extract individual elements: we have specify which matrix in third element and then which row and column of that matrix in first two elements:
<img width="440" height="200" alt="image" src="https://github.com/user-attachments/assets/3961932e-eda4-4d61-b808-bc94134afa63" />

Now we will head on next type of data structure; Factor. Factor data structure holds categorical variables. 
To create a factor we need to use factor function, we then use c meaning combined and then we create a character vector and we save them in colour object:
<img width="808" height="174" alt="image" src="https://github.com/user-attachments/assets/796079e2-b2e2-4901-804f-d7c8ca49726e" />

<img width="1042" height="192" alt="image" src="https://github.com/user-attachments/assets/737ceb41-997c-4b63-8f34-8eecffe12c2e" />
See even if we give blue, red etc--multiple times--the category/level is always three unique values.
To select individual values from factor:
<img width="1108" height="418" alt="image" src="https://github.com/user-attachments/assets/1372fce8-a37c-4a22-b5b4-7d0e711ee0a3" />

You can see the levels or category always the unique values.

The last data structure category is Dataframe. Dataframe is a two dimensional heterogenous data structure in the form of rows and columns. It is the most important data structure in R. You will use dataframe most of the time. so let's go ahead and actually create a dataframe. Data.frame function needs to be used to create a dataframe. We will create a dataframe with two columns: first column contains fruit names and second column contains cost (of the fruit).

```r
data.frame(fuit_name=c("Apple","Orange","Grape"),Fruit_cost=c(100,90,150))
```

<img width="1324" height="174" alt="image" src="https://github.com/user-attachments/assets/3ff7c25f-eed9-4390-8117-8dbba35a8b8f" />

Now store the dataset in an object called "Fruit"

<img width="1514" height="258" alt="image" src="https://github.com/user-attachments/assets/21d1b6ed-2815-422f-beae-06520b1ded23" />

```r
View(Fruit)
```

<img width="496" height="304" alt="image" src="https://github.com/user-attachments/assets/12536b1e-59f7-4c8f-8e3f-2736525e888a" />

Now let's see how to extract a column. To do this we first write the name of the data frame followed by $ sign and column name

<img width="1474" height="116" alt="image" src="https://github.com/user-attachments/assets/f2e64c81-3a66-40c5-947b-5d02dca75932" />

So extract a column from a Dataframe is very simple--all you have to do is to write the dataframename followed by dollar sign and then the column name.

<img width="2122" height="1142" alt="image" src="https://github.com/user-attachments/assets/e76c8534-b459-482c-a780-302e2c237344" />

Now let's work with some in-built functions--so we will see these functions in top of the iris dataset. To view the dataset we will use 'view' function. 

```r
View(iris)
```

<img width="1258" height="850" alt="image" src="https://github.com/user-attachments/assets/c18009f2-4ac0-4f72-b06e-e148792ae3ef" />

In iris dataset, columns 2-5--contain features and the last column is the class variable with three classes: written in text. 

Now use the first in-built function 'str' representing structure.

```r
str(iris)
```

str tells us the full structure of the dataframe:

<img width="1428" height="288" alt="image" src="https://github.com/user-attachments/assets/71a37fbb-8a11-49a7-b36f-fca16e7a3ebd" />

It says us the dataset has 150 observations and five variables. It says that the features are 'num' or numeric variables and the output is facto variable. 

Then we have 'head' function through which we can glance the fist five rows of the dataset.

```r
head(iris)
```

<img width="1152" height="334" alt="image" src="https://github.com/user-attachments/assets/910f93ab-50b3-4bfa-ba8f-03aed32c8003" />

To see the first 10 rows:

```r
head(iris,n=10)
```

<img width="1186" height="420" alt="image" src="https://github.com/user-attachments/assets/0416bd5b-559d-4006-bb64-f2fc9610ef0e" />

Like 'head' function, we also have 'tail' function through which we can see the last 6 data points:
<img width="1128" height="344" alt="image" src="https://github.com/user-attachments/assets/59733667-2fd5-4031-b402-e9527be0473a" />

similarly, to view the last 10 points:

```r
tail(iris,n=10)
```
<img width="1130" height="470" alt="image" src="https://github.com/user-attachments/assets/8435805a-9abf-4bd0-bf0f-fae518e6507a" />

Then we have 'table' function: which is to find the count/frequency categorical values in categorical variable column.
So we have only one categorical column called 'Species':

```r
table(iris$Species)
```

<img width="642" height="170" alt="image" src="https://github.com/user-attachments/assets/8cad730c-d1a8-4f3a-89af-526fb2cba57d" />

Then we have arithmetic functions: min,max, mean, and range.

```r
min(iris$Sepal.Width)
max(iris$Sepal.Width)
mean(iris$Sepal.Width)
range(iris$Sepal.Width)
```

<img width="606" height="318" alt="image" src="https://github.com/user-attachments/assets/13142f65-e596-4d29-9a52-4c28cce860a2" />
To check the first element's value in Sepal.Length:
```r
if (iris$Sepal.Length[1] > 1) {
  print("Yes, Sepal.Length[1] is greater than 1")
}
```
<img width="1116" height="162" alt="image" src="https://github.com/user-attachments/assets/075bac55-31b7-494d-8ba0-80b266bf5a14" />

```r
if (iris$Sepal.Length[1] < 1) {
  print("Yes, Sepal.Length[1] is lower than 1")
}
```
In the following case, we do not get any result since the condition is not fullfilled:

<img width="870" height="166" alt="image" src="https://github.com/user-attachments/assets/141d72f1-7c68-4969-9dc5-1d123ea3444e" />

```r
if (iris$Sepal.Length[1] > 1) {
    print("Yes, Sepal.Length[1] is greater than 1")
  } else {print("No, Sepal.Length[1] is not greater than 1")}
  
```
<img width="1104" height="186" alt="image" src="https://github.com/user-attachments/assets/a170066d-0862-47c9-85ef-609aa8565dbb" />

# Looping Statement
Looping statement is usually used to repeat a task. There are two loops--1) For loops and 2) While loops. We will start with for loops. 
So For loops iterates over a list or a particular sequence of items. 

# difference between -> amd <-
<img width="1410" height="962" alt="image" src="https://github.com/user-attachments/assets/22d5f391-ebd0-488c-a3a6-f7ab7ce7479d" />
<img width="1870" height="1214" alt="image" src="https://github.com/user-attachments/assets/41e89e34-f10b-4882-ade1-8fd8edb1042e" />

<img width="1536" height="894" alt="image" src="https://github.com/user-attachments/assets/c44fa184-1213-4f36-a242-fbeaa6467bb9" />
<img width="1798" height="782" alt="image" src="https://github.com/user-attachments/assets/212b9c58-6d2b-4436-a95e-d54a08e1db5b" />

So first create a vector:
<img width="510" height="126" alt="image" src="https://github.com/user-attachments/assets/1d6666c8-9521-486a-b5fc-b9dfbcb61f5a" />

or 

<img width="478" height="116" alt="image" src="https://github.com/user-attachments/assets/fea5bc18-cc8b-4673-a463-e38112825579" />

Now with For loop, I will add 5 to each of the elements in the vector. 

<img width="464" height="526" alt="image" src="https://github.com/user-attachments/assets/350d249c-f8e5-4b90-a8d5-17cd48ca537b" />

Now I will show while loop:

<img width="418" height="400" alt="image" src="https://github.com/user-attachments/assets/28eda3dd-dfc5-4bd0-967e-58599458b2f0" />

# User-defined Function
Now let's talk about user defined function. 

<img width="1452" height="964" alt="image" src="https://github.com/user-attachments/assets/ef589c00-4a74-437f-8b1a-a6718591b7a3" />


User defined function is used to perform any task. Let's suppose we want to create a calculator. To create calculator you want to create individual module for each different operation like addition, subtraction, multiplication and division. 
So we will create a function with the name add five which will basically take a number and add 5 to it. To create a function we will use keyword 'function' followed by parenthesis where we will give parameters. Inside the body within curly brackets you will define the function supposed to do:
I will store the function as an object named 'add5':

```r
add5=function(x){
  print(x+5)
}

```

Now call the above-defined function and pass a value of x:

```r
add5(1)
```
<img width="232" height="92" alt="image" src="https://github.com/user-attachments/assets/b5c59839-4816-4471-b9f3-e6b37299c3b1" />

so this way you create user-defined function. 
So these are some of the basic operations with the r language. 

# Data Manipulation

Now we will see what is data manipulation and how we perform data manipulation.


Let's try to understand data manipulation better. Let's assume that our data manager has given us a huge dataset of 1 million rows and 10,000 columns. Now let's suppose your data manager has given you a task of finding out all the employees whose salary is over £100,000 and age is greater than 50. So how do you do it? Obviously you cannot manually check 1 million rows to check the employee's salary and age--right? It would be very time consuming. So here the data manipulation operation comes in. So all you have to do is write one simple line of code and you can easily extract all of those employees whose salary is over £100,000 and age is over 50. To perform data manipulation operation with R, we have the deployer package This deployer package is based on grammar of data manipulation and it makes data manipulation task extremely easy. 

<img width="1436" height="742" alt="image" src="https://github.com/user-attachments/assets/d375bf11-ed41-4886-8465-2665632bd8f8" />

```r
install.packages("readxl")
install.packages("dplyr")
```

<img width="1344" height="386" alt="image" src="https://github.com/user-attachments/assets/e8ffecad-e26c-4b62-9444-a17eadbb01dc" />

<img width="1530" height="550" alt="image" src="https://github.com/user-attachments/assets/101e42b1-9caa-48a1-9ecd-0f055960a227" />

```r
employee <- read_excel("C:\\Users\\IAGhe\\OneDrive\\Documents\\r\\employee.xlsx")
```

<img width="1514" height="456" alt="image" src="https://github.com/user-attachments/assets/fec56d8c-6d44-4872-9e14-d51e6b89c7e6" />


```r
employee <- read_excel("C:/Users/IAGhe/OneDrive/Documents/r/employee.xlsx")
```

<img width="1422" height="626" alt="image" src="https://github.com/user-attachments/assets/b277a6b9-4ad6-436f-9b72-c6c76083b120" />

```r
result <- employee %>%
  filter(salary > 100000, age > 50)

```
<img width="762" height="676" alt="image" src="https://github.com/user-attachments/assets/9b800f80-6264-43fe-ab91-b0e2c2c030a0" />

<img width="1008" height="182" alt="image" src="https://github.com/user-attachments/assets/8258e6c3-5203-4d0a-a9cb-3596e53623db" />

```r
install.packages("readxl")
install.packages("dplyr")

library(readxl)
library(dplyr)

employee <- read_excel("C:/Users/IAGhe/OneDrive/Documents/r/employee.xlsx")

result <- employee %>%
  filter(Salary > 100000, Age > 50)

result
```

<img width="1320" height="434" alt="image" src="https://github.com/user-attachments/assets/3f7da710-2c4b-496f-bf87-81ee91d7b2c0" />

<img width="1652" height="594" alt="image" src="https://github.com/user-attachments/assets/0968f960-7961-444b-a38d-79512c95ec24" />

<img width="1682" height="816" alt="image" src="https://github.com/user-attachments/assets/50e4d0c0-2fc5-47f6-9777-af277f67af60" />

<img width="1358" height="1078" alt="image" src="https://github.com/user-attachments/assets/7d6f53aa-26fa-481a-8b44-f6df764a5a7f" />
<img width="1252" height="1158" alt="image" src="https://github.com/user-attachments/assets/339c85d7-b8a5-4944-8dfc-5681ce852151" />

<img width="1674" height="524" alt="image" src="https://github.com/user-attachments/assets/f55fe9e7-59d2-4306-844b-d032f81450dc" />

To see the number of rows in employee dataset:
<img width="272" height="128" alt="image" src="https://github.com/user-attachments/assets/aaa902fb-cd33-4536-b7db-eb1c238a285d" />

To see the number of columns in employee dataframe:
<img width="340" height="84" alt="image" src="https://github.com/user-attachments/assets/f844df6c-b53c-4a08-ac2e-20196b103bfa" />

Use the following command to view the dataframe:

```r
View(emplyee)
```

<img width="1008" height="664" alt="image" src="https://github.com/user-attachments/assets/5027a172-d3ad-4857-b57e-7e5dee6a4b16" />

pronounce the package as depliar (
dplyr)
%>%--this is called pipe operator

To select individual columns we will use 'select' function which is part of dplyr package:

```r
employee %>% select(2,3)
```

<img width="536" height="310" alt="image" src="https://github.com/user-attachments/assets/fcaaf06f-c3d4-4df2-93b2-9f1689999759" />
Remember indexing in R starts with 1.

we can store selected rows as an object called 'laptop_1_2':

```r
employee %>% select(2,3)->laptop_1_2
```

to select multiple consecutive columns, give colon:
```r
employee %>% select(1:3)->laptop_1_3
```

```r
employee %>% select(1:3)->laptop_1_3
View(laptop_1_3)
```
Now we can use column names instead of column index:

```r
employee %>% select(Salary,Age)->laptop_cpp
View(laptop_cpp)
```

<img width="556" height="410" alt="image" src="https://github.com/user-attachments/assets/a71cfdd5-c77e-4b65-b4a7-0a47ef281d1c" />

To select multiple consecutive columns with column names:

```r
employee <- read_excel("C:/Users/IAGhe/OneDrive/Documents/r/employee.xlsx")

result <- employee %>%
  filter(Salary > 100000, Age > 50)

result


employee %>% select(employeeID: Age)->laptop_cpp
View(laptop_cpp)


```

<img width="830" height="630" alt="image" src="https://github.com/user-attachments/assets/529a459b-fb82-4b70-8e61-8ca07bf0eff3" />

You can also use select function to select those columns started with certain letters and/or end with certain letters:
<img width="990" height="212" alt="image" src="https://github.com/user-attachments/assets/0cb0e021-33de-4d9d-94a6-05a0dd5f6e2f" />

```r
employee %>% select(starts_with("Sa"))->laptop_cpp
View(laptop_cpp)

```
<img width="308" height="318" alt="image" src="https://github.com/user-attachments/assets/6c8c6e40-4e6d-4ac0-b5b0-d2bbc97bc11b" />

Now to select columns that ends with certain letters:

<img width="768" height="180" alt="image" src="https://github.com/user-attachments/assets/3b52c782-b875-496f-9d52-7bad8abc76b5" />

```r

employee %>% select(ends_with("D"))->laptop_cpp
View(laptop_cpp)

```

<img width="684" height="708" alt="image" src="https://github.com/user-attachments/assets/68b02ef5-1f0c-4827-9d9d-297827b8a46d" />

Now this way 'select' function works to select individual columns from the entire dataset.

Now we'll learn about 'filter' function which is used to select certain records based on the certain conditions:

For example we want to select those rows where column 'company' has the value 'Dell' and store them in the opject 'laptop_Dell':

<img width="804" height="94" alt="image" src="https://github.com/user-attachments/assets/1436dfe5-3204-4b16-b651-3c451586863d" />

Let's give another condition where we want to select all records in 'laptop' dataset where the values of 'inches' column is greater than 15:

<img width="742" height="160" alt="image" src="https://github.com/user-attachments/assets/35100004-2bf4-4b8b-a9c7-454ebb313aba" />

so if you glance of selected object 'laptop_15_inch':

<img width="1442" height="502" alt="image" src="https://github.com/user-attachments/assets/d06e1305-b253-4e09-86a4-7cc253bbe6e2" />

With filter functions we can give multiple conditions with 'and' operator:

<img width="1058" height="148" alt="image" src="https://github.com/user-attachments/assets/78e459e4-9a28-425d-8a9d-920e1c8f04c0" />

It select the following:
<img width="1440" height="372" alt="image" src="https://github.com/user-attachments/assets/47b3e899-878a-4432-a04c-a32c17467019" />


Now we can also combine 'select' and 'filter' function together--through which we can select only certain columns and certain records:

<img width="1408" height="100" alt="image" src="https://github.com/user-attachments/assets/1099af3e-1b44-4ef1-a1dd-4cbd6ecf18c0" />

Now we can see the attached:

<img width="722" height="480" alt="image" src="https://github.com/user-attachments/assets/d51388df-ef71-40f0-9803-2435d1993aef" />

Let's give another example:

<img width="1424" height="226" alt="image" src="https://github.com/user-attachments/assets/f1474379-13ac-4035-9cb3-273d6d4db55b" />

And we get the attached:

<img width="1214" height="506" alt="image" src="https://github.com/user-attachments/assets/ff5ad737-9651-4cd2-893f-5f0eb5dcbedb" />

This is how we can perform different data manipulation operation through dplyr package. 
# Comment Sign
<img width="1448" height="804" alt="image" src="https://github.com/user-attachments/assets/c5cfbb0b-1581-42fc-968b-7252b0c1b991" />
<img width="1366" height="960" alt="image" src="https://github.com/user-attachments/assets/66a98fc4-4edd-4239-baff-2de007b5e0aa" />

# Data Visualisation

<img width="2070" height="970" alt="image" src="https://github.com/user-attachments/assets/205f893a-4d23-4180-afd0-add4f44be38d" />
Now we will learn visualisation of data through ggplot2 package. Now consider the same example of a excel sheet with lots of rows and lots of columns. without charts or graphs you will understand anything. 

<img width="1678" height="642" alt="image" src="https://github.com/user-attachments/assets/4fc388c7-f7bc-40cf-a48e-1cd7f054e73c" />

In R ggplot2 package is used for visualisation. ggplot2 is based on the grammar of data visualisation. Each language has a grammar associated with it and visualisation is like a grammar--so it has also grammar associated with it. Through ggplot2 you can stack layers of data on each other. First you need decide which layers of data you want to use. first you have to decide data layer (which columns to visualise), then aesthetic layer, which data column will be on x axis and which columns on y-axis and which columns will only determine the colours of the plots. After aesthetic layer, we have geometric layer--these geometries are basically the plot you build. scatter plot, histogram, box plot--all are geometries--so these are the some of the basics of data visualisation. 

Our first step will be to load ggplot2 library:

```r
library(ggplot2)
```
```r
# install package
install.packages("ggplot2")
# load the package
library(ggplot2)
# View a builtin dataset in R
View(diamonds)
```
<img width="1354" height="750" alt="image" src="https://github.com/user-attachments/assets/7cfd35e9-9716-4a35-b89c-84b4b28c409c" />

let's check number of rows and columns in diamonds dataset:

<img width="384" height="182" alt="image" src="https://github.com/user-attachments/assets/262692af-6301-47e8-ab33-36de5ceed023" />

Now let's try to understand the diamonds dataset properly:

```r
?diamonds
```
<img width="1464" height="894" alt="image" src="https://github.com/user-attachments/assets/40cd9b57-427f-4b24-a8bc-a46cf25ef1c4" />

In the marked bin you can see the description of the dataset.
So let's make some plots on the dataset starting with the histogram. With the help of histogram we can do univariate analysis. By univariate analysis, we mean we can understand one column. With histogram, we can understand the distribution of single column. so let's make a histogram for the price column.

```r
ggplot(data=diamonds,aes(x=price))+geom_histogram()
```

<img width="1246" height="922" alt="image" src="https://github.com/user-attachments/assets/bbdeb9ee-f900-46d9-a11b-0744dc942218" />

So now we have successfully made the histogram for price column. Now let's break down the syntax. 
We told that ggplot stacks layers. First layer is data layer where we specify the data

```r
library(ggplot2)
ggplot(data=diamonds)
```
It shows:
<img width="1354" height="974" alt="image" src="https://github.com/user-attachments/assets/2ba22313-ff8c-47e7-aa13-3eb501b5e274" />

The second layer is aesthetic layer where we specify the variable whose histogram needs to be made

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=price))
```
It will show the following. You can see that based on the selected variable, it has mapped the axis.
<img width="1308" height="974" alt="image" src="https://github.com/user-attachments/assets/e95e174f-b46f-4e0f-b256-49a360f24869" />

The third layer is the geometry layer. to add geometry layer we use '+' and then add the layer. We want to create histogram in geometry layer, so we will use geom_histogram function.

```r

library(ggplot2)
ggplot(data=diamonds,aes(x=price))+geom_histogram()

```
Now we can see:

<img width="1296" height="982" alt="image" src="https://github.com/user-attachments/assets/a5249757-5875-4c41-8241-bcb11abe5fcc" />

So now we got everything. No go ahead and add some colour to the histogram. To do this we have to add 'fill' attribute inside the geom_histogram function.

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=price))+geom_histogram(fill='green')
```
We get:
<img width="1304" height="972" alt="image" src="https://github.com/user-attachments/assets/abb61d7c-f07a-4a43-8f09-bf5535eb87b0" />

I can now add a boundary colour to all of the bins. To do this we have to use 'col' attribute. 

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=price))+geom_histogram(fill='green', col='orange')
```
This gives us:
<img width="1294" height="966" alt="image" src="https://github.com/user-attachments/assets/4749f8ca-aa96-48ce-90c5-5619598404b8" />
The histogram is used to understand the distribution of a continuous variable and bar plot is used to understand the distribution of a categorical variable.
Now we will draw  bar plot to understand the distribution of the categorical variable:

We'll use barplot for the 'cut' column:

<img width="1464" height="840" alt="image" src="https://github.com/user-attachments/assets/d93f2528-820a-4ba9-9bdf-dd46a6d6dc7e" />

We will use geom_bar() function to plot the bar plot:

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=cut))+geom_bar()
```
This gives us the following:

<img width="1286" height="940" alt="image" src="https://github.com/user-attachments/assets/433f986a-7713-41d6-8f90-15786943fed5" />

Now add coulour to the bar plot:

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=cut))+geom_bar(fill='palegreen4')

```
This gives us the following:
<img width="1256" height="972" alt="image" src="https://github.com/user-attachments/assets/170e8776-068c-4e65-88d2-592205f5b5f0" />

Now if we want add colour to the bar based on the values in cut column, we have to put fill attribute inside the aes function and set its value to column name.
```r
library(ggplot2)
ggplot(data=diamonds,aes(x=cut,fill=cut))+geom_bar()

```

This will give us:
<img width="1280" height="998" alt="image" src="https://github.com/user-attachments/assets/8d190cea-4003-4ac9-872b-bdbf2055d1b8" />

## Scatter Plot
Now let's create a scatter plot. Through scatter plot we can understand the distribution between two numeric columns. so how does one numeric column vary with another numerical column. In our example, we will try to understand how the price of diamond vary with the carat value. 
So in aesthetic layer I will map price on y axis and carat on x-axis. Then since I have to create a scatter plot, I will use geom_point() function:

```r

library(ggplot2)
ggplot(data=diamonds,aes(y=price,x=carat))+geom_point()
```
This will give us:

<img width="1298" height="1010" alt="image" src="https://github.com/user-attachments/assets/f4b965ed-4d11-437e-9cda-66a4d22129ea" />

here each point shows one diamond with associated price and carat value.

Now to see whether a diamond with a given price and carat is good...ideal etc. we have to put 'col' argument inside the aes function and set its value to column name 'cut':

```r
library(ggplot2)
ggplot(data=diamonds,aes(y=price,x=carat, col=cut))+geom_point()


```
This gives us: 

<img width="1314" height="988" alt="image" src="https://github.com/user-attachments/assets/6712ac86-d2b8-4d47-998d-abb12a025866" />

Now we can see each diamond's price, carat and cut values.

## Box plot

Now we will draw boxplot. 
I boxplot we try to know how a numeric variable changes with a categorical variable. In this example we will try to understand how the caret value of diamond changes with the clarity of a diamond. so in this case we will map the clarity column on x-axis and caret column on y-axis inside the aes function and we will use geom_boxplot() function for this:

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=clarity,y=carat))+geom_boxplot()

```

This gives us:
<img width="1306" height="982" alt="image" src="https://github.com/user-attachments/assets/0cedcf2b-6371-4ec0-880c-de532e514474" />

Here first horizontal line first quartile, 2nd one median and 3rd one third quartile--dots at each end are outliars. 

Now to fill the boxplots based on the clarity of the diamond:

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=clarity,y=carat, fill=clarity))+geom_boxplot()

```

This gives us:

<img width="1276" height="978" alt="image" src="https://github.com/user-attachments/assets/39d9d3e7-82ca-40a1-b435-a0e1e66e6147" />

This way each boxplot has different colour. X -axis contains the categorical values of column clarity and each value is shown with different colour. 

Now we will fill with 'cut' column in aes function. Now each box plot may have multi-colours since x-axis does not contain the categorical value of cut column.

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=clarity,y=carat, fill=cut))+geom_boxplot()

```
This gives us: 
<img width="1324" height="996" alt="image" src="https://github.com/user-attachments/assets/f40c0805-5955-4048-81b4-e6025968e3ee" />

So here we got for carity value multiple boxplots (each representing one cut value). 

So now will create one subplot for each cut value--so I will add a new function called faced_grid() function. Then I will give tilda (~) symbol followed by the column name on which subplots will be made--here it is 'cut':

```r
library(ggplot2)
ggplot(data=diamonds,aes(x=clarity,y=carat, fill=cut))+geom_boxplot()+facet_grid(~cut)

```
This gives us:

<img width="2312" height="1550" alt="image" src="https://github.com/user-attachments/assets/a753b75d-09a1-4111-9b80-123e9320fc5f" />

See 'cut' column has five categories and for each category in the above boxplot, a subplot has been  created

Now we will do one more thing in visualisation---that is we will add theme layer to our plot--we want to change the background colour to pale green. We will use element_rect function for that since everything is rectangular:

```r
library(ggplot2)

data(diamonds)  # load the diamonds dataset

ggplot(data = diamonds, 
       aes(x = clarity, y = carat, fill = cut)) +
  geom_boxplot() +
  facet_grid(~ cut) +
  theme(plot.background = element_rect(fill = "palegreen"))
```
This gives us:
<img width="1286" height="900" alt="image" src="https://github.com/user-attachments/assets/404e0a17-b051-4a86-b26f-aaea7b947761" />

Now this looks more beautiful--isn't it. Like this we can add theme to our plot.

Now let's do some case study, we will  use pokemone dataset and use data manipulation and visualisation techniques on it. 
so first task will be to load the dataset using read.csv function and store the dataset as pokemon object. 


<img width="822" height="122" alt="image" src="https://github.com/user-attachments/assets/79132d13-cba1-4241-a6f1-e4775158c7ad" />

<img width="1770" height="942" alt="image" src="https://github.com/user-attachments/assets/fcee06ed-1815-410a-8555-cb6c1de90470" />

<img width="1752" height="1074" alt="image" src="https://github.com/user-attachments/assets/b62c93f3-8c1d-4bc0-a9ea-98c01f3b5d5e" />
<img width="1468" height="870" alt="image" src="https://github.com/user-attachments/assets/0655771e-63d0-4972-be21-241e0d5dde5c" />

<img width="1266" height="912" alt="image" src="https://github.com/user-attachments/assets/052450bc-2373-4e6c-8084-41cee3ab72d0" />
<img width="1740" height="918" alt="image" src="https://github.com/user-attachments/assets/0ff1a8eb-7d61-4876-b7f1-885b564adc1a" />

<img width="1132" height="778" alt="image" src="https://github.com/user-attachments/assets/f46c834c-df0b-419c-806f-9735ce1f9a33" />

<img width="1320" height="856" alt="image" src="https://github.com/user-attachments/assets/e8b5a2d8-4c4b-4218-a9bc-be6c7619e38c" />

<img width="1690" height="848" alt="image" src="https://github.com/user-attachments/assets/33af44ed-9ad7-44a3-8030-4e0a854579d3" />


Time:2:31:15