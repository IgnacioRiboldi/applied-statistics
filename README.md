# applied-statistics
Repository for Applied Statistics module - ATU
This project is written in a Jupyter Notebook, using Python Language and some of their packages that are mentioned below.

## How to Clone This Repository

To get a copy of this project on your local computer, follow the following steps:

### Step 1: Open your terminal

Open your terminal on your computer.

### Step 2: Clone the repository

Run the following command:

git clone https://github.com/IgnacioRiboldi/applied-statistics.git

### Step 3: Open the project

The repository is now available on your local computer.


## Packages that have to be installed:

%pip install + packeages shared in "requirements.txt" file.

## Problem 1 Import iris Data Set

On this problem I am using sklearn to import iris data set and then pandas to load, organise and analyse the data.

After I use matplotlib to create the histogram.

### Sources used for this problem

Iris data set
https://scikit-learn.org/stable/api/sklearn.datasets.html

https://scikit-learn.org/1.4/auto_examples/datasets/plot_iris_dataset.html

How to import URL 
https://www.w3schools.com/python/ref_requests_get.asp

Build a Histogram with Mayplotlib
https://www.w3schools.com/python/matplotlib_histograms.asp

https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.hist.html



## Problem 2: Petal Length and Petal Width

Pearson correlation: I used pearsonr() to measure the relationship between petal length and petal width.

Scatter plot: I used Seaborn's regplot() to visualise the relationship and its regression line.

Species comparison: I used groupby() to calculate the correlation for each species separately.

The overall correlation was approximately 0.96, showing a strong positive relationship. However, the correlations were lower when analysing each species separatel

### Sources used for this problem
- [Scikit-learn – Iris dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html)
- [SciPy – Pearson correlation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html)
- [Seaborn – Regression plots](https://seaborn.pydata.org/tutorial/regression.html)


## Problem 3: Comparing Species Using t-Tests

### Sources used for this problem

- Introduction to T-tests: https://www.datacamp.com/tutorial/an-introduction-to-python-t-tests

- T-Statistic: https://www.datacamp.com/tutorial/t-statistic

- P-Value: https://numiqo.com/tutorial/p-value

- scipy packcage: https://docs.scipy.org/doc/scipy-1.18.0/reference/stats.html

- Statistic support: https://online.stat.psu.edu/stat100/Lesson10

- Table result: https://www.geeksforgeeks.org/python/how-to-make-a-table-in-python/

- Lambda funtion: https://www.datacamp.com/tutorial/python-lambda-functions

## Problem 4: Comparing the Species Using ANOVA

- A little bit about ANOVA: https://www.datacamp.com/tutorial/anova-test?utm_cid=19589720821&utm_aid=157098104775&utm_campaign=230119_1-ps-other~dsa-tofu~all_2-b2c_3-europe_4-prc_5-na_6-na_7-le_8-pdsh-go_9-nb-e_10-na_11-na&utm_loc=1007850-&utm_mtd=-c&utm_kw=&utm_source=google&utm_medium=paid_search&utm_content=ps-other~europe-en~dsa~tofu~tutorial~data-analysis&gad_source=1&gad_campaignid=19589720821&gbraid=0AAAAADQ9WsF66MZTa_skiavxDsZ9yE-4y&gclid=CjwKCAiAt6_YBhA7EiwAeGntHFnrWOrKtRtZVfoTTYM3tdKAFwwTvG6J1JOpksKyPQB1t6JUcgKrYhoCFN8QAvD_BwE


Null Hypothesis and Alternate Hypothesis:

Hypothesis testing:

- https://www.datacamp.com/tutorial/hypothesis-testing

- https://medium.com/@ja_x/hypothesis-testing-with-python-98527807d1d1

- https://www.w3schools.com/python/scipy/scipy_statistical_significance_tests.php

One-way ANOVA - F-Statistic and P-Value

- https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.f_oneway.html