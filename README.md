# Customer Shopping Behavior Analysis using Azure Data Explorer

## Project Overview

This project analyzes customer shopping behavior data to derive insights about purchasing patterns, customer demographics, and payment preferences. The cleaned data is prepared for further analysis using Azure Data Explorer.

## Dataset Description

### Raw Data (`customber shopping beahivor.csv`)
- **Records:** 3,902 customer transactions
- **Columns:** 16 attributes including:
  - `Customer ID` - Unique customer identifier
  - `Age` - Customer age
  - `Gender` - Customer gender
  - `Item Purchased` - Product bought
  - `Category` - Product category (Clothing, Footwear, Accessories, Outerwear)
  - `Purchase Amount (USD)` - Transaction amount
  - `Location` - US state
  - `Size` - Product size (S, M, L, XL)
  - `Color` - Product color
  - `Season` - Purchase season (Spring, Summer, Fall, Winter)
  - `Review Rating` - Customer rating (1-5)
  - `Subscription Status` - Subscription membership
  - `Discount Applied` - Discount usage
  - `Previous Purchases` - Historical purchase count
  - `Payment Method` - Payment type (Credit Card, PayPal, Venmo, Cash, etc.)
  - `Frequency of Purchases` - Purchase frequency pattern

### Processed Data (`export.csv`)
- **Records:** 3,900 cleaned transactions
- **Columns:** 9 key attributes selected for analysis:
  - `Age`, `Gender`, `Purchased`, `category`, `Amount`, `Location`, `Season`, `Rating`, `payment_method`

## Data Processing Pipeline

The Jupyter notebook (`Customer_shoopping_analysis.ipynb`) performs the following operations:

1. **Data Loading** - Import raw CSV data using pandas
2. **Null Value Handling** - Remove records with missing values
3. **Duplicate Removal** - Eliminate duplicate entries
4. **Column Renaming** - Standardize column names for consistency
5. **Feature Selection** - Drop unnecessary columns
6. **Data Export** - Save cleaned data for Azure Data Explorer ingestion

## Project Structure

```
Customer_analysis/
├── README.md                           # Project documentation
├── customber shopping beahivor.csv     # Raw dataset (3,902 records)
├── Customer_shoopping_analysis.ipynb   # Data cleaning notebook
└── export.csv                          # Cleaned dataset (3,900 records)
```

## Technologies Used

- **Python** - Data processing
- **Pandas** - Data manipulation and analysis
- **Jupyter Notebook** - Interactive development
- **Azure Data Explorer** - Data analytics platform

## Getting Started

### Prerequisites
- Python 3.x
- Pandas library
- Jupyter Notebook

### Installation
```bash
pip install pandas jupyter
```

### Usage
1. Clone this repository
2. Open `Customer_shoopping_analysis.ipynb` in Jupyter Notebook
3. Run cells sequentially to process the data
4. Import `export.csv` into Azure Data Explorer for advanced analytics

## Key Insights

- **Product Categories:** Clothing, Footwear, Accessories, Outerwear
- **Payment Methods:** Credit Card, PayPal, Venmo, Cash, Bank Transfer, Debit Card
- **Geographic Coverage:** Multiple US states
- **Seasonal Data:** All four seasons represented

## License

This project is for educational and analytical purposes.

## Author

Pankaj Kumar
