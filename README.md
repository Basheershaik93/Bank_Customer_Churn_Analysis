# Bank Customer Churn Analysis

A Power BI dashboard that looks at why customers leave a bank and which groups are most likely to go.

I picked this dataset because churn is one of those problems every bank actually cares about. Keeping a customer is cheaper than finding a new one, so I wanted to see who is leaving and what they have in common.

![Dashboard](Bank_Customer_Churn_Dashboard.jpg)

## What's in this repo

- `DataSet/` has the raw data (10,000 customers) and a data dictionary explaining each column
- `Bank_customer_churn.pbix` is the Power BI file, so you can open it and click around
- `Bank_Customer_Churn_Dashboard.pdf` and `.jpg` are the dashboard if you don't have Power BI

## About the data

10,000 customers from France, Germany and Spain. Each row has things like age, gender, credit score, balance, how many years they've been with the bank, and whether they left (`Exited`). There are no missing values, so there was no cleaning to do.

## What I did

I added a few columns and one measure in Power BI to make the data easier to read:

- **Age Group**: 18-30, 31-40, 41-50, 51-60 and 60+
- **Credit Score Band**: Poor, Fair, Good, Very Good and Excellent
- **Balance Band**: Zero Balance, Up to 100K, 100K-150K and Above 150K
- **Churn Rate %**: the average of the `Exited` column, which gives the share of customers who left

The dashboard has three cards (total customers, churned customers, total deposits), charts for churn by age group, gender, balance band, geography and active status, and slicers for geography, credit card, credit score band and tenure. Clicking any chart filters the rest of the page.

## What I found

Out of 10,000 customers, 2,037 left, so the overall churn rate is about 20.4%.

- **Germany stands out.** 32.4% of German customers left, compared to about 16% in France and Spain.
- **Age matters a lot.** Churn jumps to 34% for customers aged 41-50 and 56% for 51-60. Under 30 it's only 7.5%.
- **Inactive members leave more.** 26.9% of inactive members churned versus 14.3% of active ones. They also make up about 64% of everyone who left.
- **Women churn more than men.** 25.1% versus 16.5%.
- **Balance has a mild effect.** Customers with zero balance leave the least (13.8%), while those with 100K-150K leave the most (25.8%). That matters because they're the ones holding the most money.

## What the bank could do with this

- Focus retention efforts on customers in their 40s and 50s, especially in Germany
- Try to re-engage inactive members before they leave, with offers or a quick check-in
- Look into why Germany is so different from the other two countries

## Tools

Power BI (DAX for the columns and measure)

## How to open it

Download `Bank_customer_churn.pbix` and open it with Power BI Desktop. If you just want to look, open the PDF.

## Contact

Basheer Shaik, https://www.linkedin.com/in/shaik-basheer-b69478241
