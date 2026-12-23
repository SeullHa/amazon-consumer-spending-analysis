# Amazon Consumer Spending Analysis

## Project Overview

This project investigates the relationship between household income and Amazon consumer spending among single-person households in the United States in 2021.

Using real-world e-commerce transaction data and demographic survey responses, we conducted data cleaning, exploratory data analysis, visualization, and statistical inference to identify differences in consumer spending patterns across income groups.

- **Institution:** University of Wisconsin–Madison
- **Course:** STAT 240 – Introduction to Statistics
- **Semester:** Fall 2026
- **Project Type:** Collaborative Data Analysis Project

## Research Question

Is there a difference in mean annual Amazon spending between single-person households with annual incomes below $50,000 and those with annual incomes of $50,000 or more in the United States in 2021?

## Tools & Technologies

- R
- RStudio
- R Markdown
- tidyverse
- dplyr
- ggplot2

## Dataset

The data were obtained from Harvard Dataverse.

**Dataset:** Five years of crowdsourced U.S. Amazon purchase histories with user demographics

- Purchase histories from 2018 to 2022
- 5,027 original survey participants
- 1,037 participants in the final analytical sample

**Data Source:** [Harvard Dataverse](https://doi.org/10.7910/DVN/YGLYDY)

The original CSV files are available through the data source above.

## Data Cleaning & Processing

1. Combined purchase records and demographic survey data using participant IDs.
2. Filtered purchase records to include only transactions from 2021.
3. Selected single-person households with individually used Amazon accounts.
4. Excluded participants without valid income information.
5. Calculated transaction spending by multiplying unit price by quantity.
6. Aggregated transaction-level data into annual spending per participant.
7. Classified participants into two household income groups.

## Statistical Methodology

- Descriptive statistics
- Exploratory data analysis
- Data visualization
- Central Limit Theorem
- Welch's two-sample t-test
- Two-sided hypothesis testing
- 95% confidence interval

## Key Findings

| Income Group | Sample Size | Mean Annual Spending |
|---|---:|---:|
| Below $50,000 | 624 | $1,371.91 |
| $50,000 or above | 413 | $2,171.57 |

- **Mean spending difference:** $799.66
- **Relative spending difference:** 58.3%
- **P-value:** 2.364 × 10⁻⁶
- **95% Confidence Interval:** ($470.36, $1,128.96)

The results provide strong statistical evidence that mean annual Amazon spending differs between the two income groups. On average, participants in the higher-income group spent approximately $800 more annually than those in the lower-income group.

## Limitations

- Non-random sampling may limit generalizability.
- The observed relationship does not establish causation.
- Spending data may not fully account for taxes, shipping costs, or returns.
- The analysis focuses on a single year and two income categories.

## Future Research

- Consumer spending patterns across multiple income brackets
- Purchase frequency and average order value
- Product category preferences across income groups
- The influence of demographic factors on consumer spending
- Changes in consumer behavior over time

## Project Files

| File | Description |
|---|---|
| [data-cleaning.Rmd](data-cleaning.Rmd) | Data processing and R analysis code |
| [Research Proposal](https://seullha.github.io/amazon-consumer-spending-analysis/research-proposal.html) | Research question and proposed methodology |
| [Final Report](https://seullha.github.io/amazon-consumer-spending-analysis/final-report.html) | Complete research report and statistical findings |

### My Contributions

- Research background and data description
- Statistical methodology and hypothesis formulation
- Statistical analysis and inference
- Interpretation of statistical results
- Research report writing

