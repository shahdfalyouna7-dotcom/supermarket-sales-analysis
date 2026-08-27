# Supermarket Sales Analysis

A Python data analysis project that explores supermarket transaction data, applies core Python and object-oriented programming concepts, performs data cleaning and analysis with Pandas and NumPy, and exports the final results to Excel.

## Project Overview

The dataset contains **1,000 sales transactions and 17 columns** covering information such as:

- Branch and city
- Customer type and gender
- Product line
- Unit price and quantity
- Sales and gross income
- Date and time
- Payment method
- Customer rating

The project progresses through multiple milestones, from Python fundamentals and OOP to NumPy processing, Pandas analysis, Pivot Tables, and Excel reporting.

## Key Analysis Results

- **Top sales branch:** Giza
- **Highest-rated product line:** Food and beverages
- **Most-used payment method:** Ewallet
- **Missing values:** 0
- **Duplicate rows:** 0

## What the Project Demonstrates

### Python Fundamentals
- Lists and dictionaries
- `map`, `filter`, sorting, and list comprehensions
- Custom functions
- Exception handling

### Object-Oriented Programming
- Classes and objects
- Encapsulation
- Inheritance
- Polymorphism
- Custom exceptions

### NumPy
- NumPy arrays
- Vectorized calculations
- Boolean filtering
- Mean, minimum, maximum, and standard deviation

### Pandas & Data Analysis
- Data inspection
- Missing-value and duplicate checks
- Column-name cleaning
- Date conversion
- GroupBy analysis
- Value counts
- Pivot Tables
- Excel export

## Excel Report

`Supermarket_Sales_Report.xlsx` contains:

- **Cleaned_Data** — cleaned supermarket transaction data
- **Pivot_Table** — sales comparison by product line and customer type
- **Analysis_Summary** — key business findings

## Project Structure

```text
supermarket-sales-analysis/
├── supermarket_sales_analysis.ipynb
├── Supermarket_Sales_Report.xlsx
├── requirements.txt
├── .gitignore
└── README.md
```

## Dataset

The notebook downloads the **Supermarket Sales** dataset from Kaggle:

`faresashraf1001/supermarket-sales`

Kaggle authentication may be required when running the download command locally.

## How to Run

1. Clone or download this repository.
2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook with Jupyter Notebook or Google Colab.
4. Make sure Kaggle access is configured if you want the notebook to download the dataset automatically.
5. Run the notebook cells in order.

## Technologies Used

- Python
- Pandas
- NumPy
- Jupyter Notebook / Google Colab
- Microsoft Excel
- Kaggle

## Skills Demonstrated

- Data cleaning and preprocessing
- Exploratory data analysis
- Business-question analysis
- Object-oriented Python
- Numerical processing
- Pivot-table analysis
- Excel reporting

## Future Improvements

- Add visualizations for branch and product-line performance
- Build an interactive Power BI dashboard
- Add monthly and daily sales trend analysis
- Add customer segmentation analysis
- Add automated tests for the Python classes

## Author

**Shahd Ayman Falyouna**

[LinkedIn](https://www.linkedin.com/in/shahd-falyouna-5875a33b7)
