# Bank Marketing Calls in PySpark

A PySpark notebook on the UCI Bank Marketing data: 41,188 phone calls a Portuguese bank made to sell term deposits, and whether each customer signed up.

## What it does

- Downloads the data, cleans it and adds two flags (married, has a personal loan).
- Plots the age distribution and the correlations between the numeric columns.
- Trains a logistic regression on age, call duration, number of contacts in the campaign and the two flags. Area under the ROC curve on a 20% test split: 0.83.
- Compares sign-up rates by how the customer was reached: 14.7% on a mobile phone against 5.2% on a landline.

## Run it

```bash
pip install pyspark pandas wget matplotlib seaborn
jupyter notebook bank_marketing_pyspark.ipynb
```

The notebook downloads the dataset itself.

## Notes

- Call duration is only known once a call has ended, so a model meant to pick who to call should leave it out. The 0.83 is higher than such a model would get.
- The two contact groups weren't assigned at random, so the gap in sign-up rates is a comparison, not the result of a controlled test.

## Data

[Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing), UCI Machine Learning Repository (bank-additional-full.csv).
