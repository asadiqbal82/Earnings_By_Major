# Analyzing and Visualizing Earnings Based On Different Majors

A small Python project where I look at college majors in the USA and their salaries, using pandas and matplotlib charts.

## Data
Dataset: "College Majors" by FiveThirtyEight
https://github.com/fivethirtyeight/data/tree/master/college-majors

Download the CSV file:
https://raw.githubusercontent.com/fivethirtyeight/data/master/college-majors/recent-grads.csv

File: `recent-grads.csv` (recent graduates, ages under 28). It is also in this repository, so you can download it from here.

Credit: The data is from FiveThirtyEight, made for their story "The Economic Guide To Picking A College Major". FiveThirtyEight says all data is from the American Community Survey 2010-2012 Public Use Microdata Series.

License: The data is under the CC BY 4.0 license (credit: FiveThirtyEight). My code is under Apache 2.0.

## Questions I answered
1. How many majors are there?
2. Which majors pay the most?
3. Which majors pay the least?
4. How are salaries spread across all majors?
5. How many men and women are in each major group?
6. Is there a link between the share of women and the salary?

## Results

**Majors**
| | Count |
|---|---|
| Total majors | 173 |
| After removing empty rows | 172 |

**Top 5 highest paying majors (median salary, USD)**
| Major | Median |
|---|---|
| PETROLEUM ENGINEERING | 110000 |
| MINING AND MINERAL ENGINEERING | 75000 |
| METALLURGICAL ENGINEERING | 73000 |
| NAVAL ARCHITECTURE AND MARINE ENGINEERING | 70000 |
| CHEMICAL ENGINEERING | 65000 |

**Top 5 lowest paying majors (median salary, USD)**
| Major | Median |
|---|---|
| LIBRARY SCIENCE | 22000 |
| COUNSELING PSYCHOLOGY | 23400 |
| EDUCATIONAL PSYCHOLOGY | 25000 |
| CLINICAL PSYCHOLOGY | 25000 |
| ZOOLOGY | 26000 |

## Charts

**Top 10 majors by median salary**

![Top 10 majors](images/01_top10_salary.png)

**Median salary of all majors**

![Salary histogram](images/02_salary_histogram.png)

**Men and women by major group**

![Men and women](images/03_men_women.png)

**Share of women vs median salary**

![Share of women vs salary](images/04_women_vs_salary.png)

## What I learned
- Remove empty rows with `dropna`
- Sort a table with `sort_values`
- Make a bar chart with `plot.bar`
- Make a histogram with `plot.hist`
- Make a scatter chart with `plot.scatter`
- Find totals for each group with `groupby` and `sum`

## How to run
1. Download `recent-grads.csv` from this repository or from the FiveThirtyEight link above.
2. Open `Earnings_By_Major.ipynb` in Google Colab.
3. Upload `recent-grads.csv` in the Files panel.
4. Click **Runtime > Run all**.

## Tools
Python, pandas, matplotlib, Google Colab
