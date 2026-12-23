# Colorectal Cancer: Genetic and Epidemiological Data Analysis in Python

By Patrick Obando Avila

Original code completed December 10, 2025.

[LinkedIn post about this project](https://www.linkedin.com/feed/update/urn:li:activity:7541491988513079296/)

After learning Python to prepare for my master's degree, I took published colorectal cancer data and used Python, pandas, Matplotlib, WordCloud, JSON, APIs, web scraping, requests, BeautifulSoup and regular expressions to answer three genetic and epidemiological questions about colon cancer and its most mentioned risk factors.

I took published colorectal cancer data and asked three questions with Python. For each one, this page shows what the original source gives and what I created from it.

This is my first bioinformatics program, written in Python to analyze and visualize published genetic and epidemiological data on colorectal cancer. As a beginner project, it applies a range of data science techniques to small datasets, to prepare me for working with larger ones, pulling data from APIs, parsing JSON and web scraping where needed.

![Colorectal Cancer Data Analysis Pipeline](data_analysis_pipeline.png)

## What I created

I took published colorectal cancer data and built new charts and calculations from it in Python. The charts, word cloud and calculated rates below are my own contribution, and I did not find them in this form in the original studies.

**Polyp Count and MUTYH Mutation Frequency: Data Visualization**

Starting from a published table, I built a pandas DataFrame and created a bar chart that shows where MUTYH variants were found most often: in people with 50 to 99 polyps, at 21%. I also exported the data to JSON so other people can easily reuse it.

**Early-Onset Colorectal Cancer by Age and Race: Rate Calculation and Visualization**

Starting from a study's patient counts, I cleaned the data with pandas and regular expressions, calculated exact rates of early-onset colorectal cancer and created two bar charts. By age, the rate rises from about 4 per 100,000 people at ages 20 to 24 to about 41 at ages 35 to 39, which matches the trend in the authors' own chart. I also calculated one overall rate for each race, which I did not find in the original paper: about 23 for Caucasians and 20 for African Americans. I exported the cleaned tables to JSON too.

**Lifestyle Risk Factors: Text Mining and Literature Search**

Starting from the text of a research article, I used web scraping to count 14 lifestyle keywords and created a word cloud from them. Obesity, alcohol and smoking came up most. I then queried the Europe PMC API to find the top three articles for each of those words.

## Question 1: How often are MUTYH variants found at each polyp count?

**What the original has:** GeneReviews gives the numbers as a table (Table 2, "MUTYH Polyposis").

**What I created:**
- **pandas DataFrame:** I typed the table into a Python dictionary and turned it into a DataFrame.
- **Data visualization:** I used the DataFrame to make a labeled Matplotlib bar chart.
- **Reusable data (JSON):** I exported the table to JSON so other people can easily reuse the data and collaborate, then read it back with Python's `json` library to check it.

**Result:** the variants were found most often in people with 50 to 99 polyps (21%, 22 of 107).

## Question 2: How common is early-onset colorectal cancer by age and race?

**What the original has:** Glover et al. 2019 gives counts, percentages and odds ratios for adults aged 20 to 39, and charts rates by age, race and gender.

**What I created:**
- **Data cleaning:** I read CSV files with pandas, removed empty rows, and pulled out the counts with regular expressions (`re`).
- **Prevalence per 100,000:** I calculated it from the counts, as people with early-onset colorectal cancer / (people with it + people without colorectal cancer) x 100,000.
- **Data visualization:** I made two side-by-side Matplotlib charts, one by age and one by race.
- **JSON export:** I saved the cleaned tables to JSON.

**Result:**

| Group | Per 100,000 people |
|---|---|
| Ages 20-24 | 3.99 |
| Ages 25-29 | 9.32 |
| Ages 30-34 | 21.30 |
| Ages 35-39 | 40.60 |
| All ages 20-39 | 19.09 |
| Caucasian | 22.87 |
| African American | 20.36 |

## Question 3: Which lifestyle factors does a colorectal cancer article mention most?

**What the original has:** a BMC Cancer 2025 article on lifestyle factors and colorectal cancer.

**What I created:**
- **Web scraping and text mining:** I got the article's full text with requests, parsed it with BeautifulSoup, and counted 14 keywords.
- **Data visualization:** I made a word cloud with WordCloud and Matplotlib.
- **REST API:** I queried the Europe PMC API for "obesity issues", "alcohol issues" and "smoking issues", to see what other problems people deal with. I parsed the JSON response to list the top 3 articles for each, with title and journal.

**Result:** the top three were obesity (16 mentions), alcohol (16) and smoking (14). This counts words in one article. It does not measure risk.

## How to run it

1. Open the notebook in Google Colab.
2. In the Files panel, make a folder named `data` and upload `age_table.csv` and `gender_race_table.csv` into it. Only Question 2 needs them.
3. Click **Runtime > Run all**. Question 3 needs the internet.

## Skills

Python, pandas, Matplotlib, requests, BeautifulSoup, WordCloud, regular expressions, REST APIs (Europe PMC), JSON, CSV, web scraping, text mining, data cleaning, data visualization, Google Colab.

## Sources

- **Question 1:** "MUTYH Polyposis", GeneReviews, 2021. https://www.ncbi.nlm.nih.gov/books/NBK107219/
- **Question 2:** Glover et al., "Epidemiology of Colorectal Cancer in Average Risk Adults 20-39 Years of Age: A Population Based National Study", Digestive Diseases and Sciences, 2019. https://pmc.ncbi.nlm.nih.gov/articles/PMC6858534/ (I typed Tables 1 and 4 into the two data files)
- **Question 3:** "Lifestyle factors and colorectal cancer prediction: A nomogram-based model", BMC Cancer, 2025. https://bmccancer.biomedcentral.com/articles/10.1186/s12885-025-14674-z (the code reads the same article from Europe PMC, PMC12308952)
