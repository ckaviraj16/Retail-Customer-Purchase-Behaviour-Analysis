# Retail Customer Purchase Behaviour Analysis Using Python

## Project Overview

This project analyzes retail customer purchase data to understand customer purchasing behaviour, spending patterns, product category performance and sales trends.

The main objective is to generate meaningful business insights that help improve customer retention, inventory management and marketing strategies.

## Business Objectives

- Understand customer purchasing behaviour.
- Identify top-performing product categories.
- Analyze customer spending patterns.
- Perform customer segmentation.
- Identify customers with declining purchase frequency.
- Understand monthly and daily sales patterns.

## Dataset Description

The project uses a synthetic retail transaction dataset designed to simulate real-world retail business operations.

- **Industry:** Retail
- **File Format:** CSV
- **Total Customers:** 1,000
- **Analysis Period:** 2023–2025
- **Data Source:** Synthetic dataset created for educational and portfolio purposes.

## Tools and Technologies

- **Python** – Programming and data analysis
- **Pandas** – Data cleaning, manipulation and aggregation
- **NumPy** – Data transformation
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Jupyter Notebook** – Interactive data analysis
- **Visual Studio Code** – Development environment

## Project Workflow

### 1. Data Exploration

- Examined dataset structure and dimensions.
- Identified data types and unique values.
- Checked missing values and duplicate records.
- Generated descriptive statistics.

### 2. Data Cleaning

- Removed duplicate records.
- Handled missing values.
- Standardized inconsistent categorical values.
- Converted purchase dates into datetime format.
- Validated data quality.

### 3. Data Transformation

Created additional columns for time-based analysis:

- Year
- Month
- Year_Month
- Day
- Day_Type

### 4. Exploratory Data Analysis (EDA)

Performed data aggregation, customer segmentation, trend analysis and visualization to address the business requirements.

## Business Requirements

1. Analyze customer purchase frequency.
2. Identify top-performing product categories.
3. Calculate average customer spending.
4. Identify high-value and low-value customers.
5. Analyze monthly purchasing trends.
6. Identify customers with declining purchase frequency.
7. Compare weekday and weekend sales patterns.

## Key Findings

| Metric | Result |
|---|---:|
| Total Customers | 1,000 |
| Total Sales | 20,845,195.95 |
| Average Purchase Frequency | 27.75 |
| Average Customer Spending | 20,845.20 |
| Top Product Category | Clothing |
| Highest Category Sales | 5,512,571.65 |
| High-Value Customers | 500 |
| Low-Value Customers | 500 |
| Highest Sales Month | October 2023 |
| Lowest Sales Month | January 2023 |
| Declining Customers | 237 |
| Weekday Total Sales | 13,463,164.00 |
| Weekend Total Sales | 7,382,031.95 |
| Weekday Average Daily Sales | 17,194.33 |
| Weekend Average Daily Sales | 23,584.77 |


## Business Insights

- Clothing is the highest revenue-generating product category.
- Customers were segmented into high-value and low-value groups based on median customer spending.
- Approximately 23.7% of customers showed a continuous decline in purchase frequency between 2023 and 2025.
- October 2023 recorded the highest monthly sales, while January 2023 recorded the lowest.
- Weekdays generated higher overall sales.
- Weekends generated approximately 37.17% higher average daily sales than weekdays.

## Business Recommendations

- Maintain sufficient inventory for the Clothing category.
- Provide loyalty rewards and exclusive offers to high-value customers.
- Encourage low-value customers to increase spending through targeted promotions.
- Introduce personalized offers to customers with declining purchase frequency.
- Investigate low-performing sales periods and develop suitable promotional campaigns.
- Allocate additional staff and inventory during weekends based on higher average daily sales.
- Regularly monitor customer purchasing behaviour to improve customer retention.

## Expected Outcomes

- Customer behaviour analysis
- Purchase trend identification
- Customer segmentation
- Business insights through visualizations

## Project Structure

```text
Retail-Customer-Purchase-Behaviour-Analysis/
│
├── Retail_Customer_Purchase_Behaviour_Analysis.ipynb
├── retail_customer_purchase.csv
└── README.md
```

## How to Run the Project

1. Download or clone the repository.
2. Install the required Python libraries.

```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the Jupyter Notebook in VS Code or Jupyter Notebook.
4. Run all cells in sequential order to view the analysis and visualizations.

## Conclusion

This project demonstrates how Python can be used to analyze retail customer purchasing behaviour and generate meaningful business insights.

The analysis helps identify customer spending patterns, high-performing product categories, purchasing trends and potential customer retention opportunities.

These insights can support data-driven decisions in retail business operations.

