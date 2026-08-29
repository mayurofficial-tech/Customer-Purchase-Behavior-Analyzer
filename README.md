# Customer Purchase Behavior Analyzer

## About

This is my practical exam project for **Data Preprocessing and Feature Engineering**.

The project uses customer, sales and product data from CSV, JSON and SQL sources. The data is cleaned, transformed and combined into a final dataset.

## Data Sources

- `users.csv` - Customer information
- `sales.json` - Sales transactions
- `inventory.sql` - Product information

## Work Done

### Data Understanding
- Checked first 5 records and `info()`
- Checked data types
- Checked missing values and duplicates
- Checked inconsistent data

### Data Cleaning
- Handled missing numerical and categorical values
- Removed duplicates
- Fixed invalid values
- Converted date columns
- Standardized categorical values

### Outlier Handling
- Used Z-score and IQR methods
- Compared both methods
- Used IQR-based Winsorization for extreme values

### Transformation
- Extracted day, month and year from dates
- Used One-Hot Encoding
- Used Ordinal Encoding
- Created Low, Medium and High spending groups
- Applied Log and Square Root transformations

### Scaling
- StandardScaler
- MinMaxScaler
- Compared summary statistics

### Feature Engineering
Created features such as:
- Purchase frequency
- Days since last purchase
- Average monthly spend
- Category-wise expenditure

## Final Result

| Dataset | Before | After |
|---|---:|---:|
| Users | 206 | 196 |
| Sales | 1006 | 994 |
| Products | 51 | 50 |

Final dataset:

**196 rows × 45 columns**

Missing values after cleaning: **0**

## Files

```text
Customer-Purchase-Behavior-Analyzer/
│
├── Dataset/
│   ├── users.csv
│   ├── sales.json
│   ├── inventory.sql
│   └── final_cleaned_dataset.csv
│
├── main.ipynb
├── Summary_Report.pdf
└── README.md
```

## Libraries

- Pandas
- NumPy
- Scikit-learn
- SciPy
- MySQL Connector

## How to Run

```bash
pip install pandas numpy scipy scikit-learn mysql-connector-python
```

Open `main.ipynb` and run the cells in order.

## Conclusion

This project helped me practice data loading, cleaning, missing value handling, outlier handling, transformation, encoding, scaling and feature engineering. The final dataset is ready for further analysis or machine learning.
