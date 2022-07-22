<img src="https://choonghyunryu.github.io/dlookr/figures/detective_2.png" width="144" height="160" /> 

(Image Credit: [Choonghyun Ryu](https://choonghyunryu.github.io/dlookr/index.html))

# Getting started with the dlookr R package: Exploring a novel data set and produce publication quality tables and reports

***

[Exploratory data analysis](https://en.wikipedia.org/wiki/Exploratory_data_analysis) is an essential first step towards determining the validity of your data and should be performed throughout the data pipeline. However, EDA is often performed too late or not at all. The [R programming language](https://en.wikipedia.org/wiki/R_(programming_language)), specifically through the [RStudio IDE](https://en.wikipedia.org/wiki/RStudio), is widely used open source platform for [data analysis](https://en.wikipedia.org/wiki/Data_analysis) and [data visualization](https://en.wikipedia.org/wiki/Data_and_information_visualization). This is because of the extensive variety of packages available and attentive community devoted to data analysis. Consequently, there are several exploratory data analysis [packages](https://arxiv.org/pdf/1904.02101.pdf), each of which have their own pros and cons. 

Here, we utilize the [dlookr package](https://github.com/choonghyunryu/dlookr) to conduct preliminary exploratory data analysis aimed at diagnosing any major issues with an imported data set. dlookr offers a clean and straightforward methodology to uncover issues such as data [outliers](https://en.wikipedia.org/wiki/Outlier), [missing data](https://en.wikipedia.org/wiki/Missing_data), as well as summary statistical reports. 

***

## Objectives
1. Load and explore a data set with publication quality tables
2. Diagnose outliers and missing values in a data set
3. Prepare an HTML summary report showcasing properties of a data set

[Please download the RMarkdown rendered materials (HTML)](https://github.com/Gchism94/Data7_EDA_In_R_Workshops/blob/main/EDA_In_R_Summer1/EDA_In_R_Summer1.html)

*** 

### What is exploratory data analysis? 
Exploratory data analysis is a [statistical](https://en.wikipedia.org/wiki/Statistics), approach towards analyzing [data sets](https://en.wikipedia.org/wiki/Data_set) to investigate and summarize their main characteristics, often through [statistical graphics](https://en.wikipedia.org/wiki/Statistical_graphics) and other data visualization methods.
 
![](https://devopedia.org/images/article/75/4833.1523705164.jpg)
(Source: Grosser 2018) 

***

## **What are some important data set characteristics?**
There are several characteristics that are arguably important, but we will only consider those covered in this workshop. 

## Diagnostics
When importing data sets, it is important to consider characteristics about the data columns, rows, and individual cells. 

***

### Variables 
Name of each variable

### Types
Data type of each variable

#### **Numerical**: Continuous
* Measurable numbers that are fractional or decimal and cannot be counted (e.g., time, height, weight)

<img src="https://d20khd7ddkh5ls.cloudfront.net/continuous_graph_angles.jpg" width="475" height="375" /> 

#### **Numerical**: Discrete
* Countable whole numbers or integers (e.g., number of successes or failures)

<img src="https://d20khd7ddkh5ls.cloudfront.net/discrete_data_graph.jpg" width="475" height="375" /> 

***

#### **Categorical**: Nominal 
Labeling variables without any order or quantitative value (e.g., hair color, nationality)

![](https://seaborn.pydata.org/_images/categorical_14_0.png)

#### **Ordinal** 
Where there is a hierarchical order along a scale (e.g., ranks, letter grades)

![](https://seaborn.pydata.org/_images/categorical_4_0.png)
 
### Missing values
AKA NAs, representing cells, rows, or columns without data 
* Missing percent: percentage of missing values 
* Unique count: number of unique values
* Unique rate: rate of unique value - unique count / total number of observations 

![](https://statisticsglobe.com/wp-content/uploads/2018/08/Table-1-Example-Data-Frame-na.omit-Function-in-R.png)

*** 

## Summary statistics: numerical variables



***

