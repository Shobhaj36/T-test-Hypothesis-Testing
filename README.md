
# T-Test Hypothesis Testing

## What is t-test hypothesis testing?

A T-test is a statistical hypothesis test used to determine whether there is a significant difference between the mean(s) of one or two groups.

- **Null hypothesis (H0):** there is no difference.
- **Alternative hypothesis (H1):** there is a difference.

At a 5% significance level, reject H0 if the p-value is below 0.05. Otherwise, fail to reject H0 (this does not prove H0 is true).

## Types of t-test

### 1. One-sample t-test
Used to compare the mean of one sample with a specific or hypothesized population mean.

**Problem statement:** The average height of Indian adult males is 165 cm.

- H0: The average height is 165 cm.
- H1: The average height is not 165 cm.

### 2. Independent two-sample t-test
Used to compare the means of two independent groups.

**Problem statement:** Check whether the mean heights of males and females in the school are the same.

- H0: The means are equal.
- H1: The means are not equal.

### 3. Paired t-test
Used to compare two related measurements from the same subjects.

**Problem statement:** The marks of 10 students were recorded before and after a coaching programme. Test at the 5% significance level whether coaching changed their mean marks.

- H0: The mean difference (after - before) is 0.
- H1: The mean difference is not 0.

## How to run

Open `T_test_Hypothesis_Testing.ipynb` in Google Colab or Jupyter and run the cells in order.
It uses NumPy and SciPy. The data is made up for practice.
