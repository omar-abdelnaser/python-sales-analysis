# Mobile & Laptop Sales Analysis | Python

This notebook explores 50,000 mobile phone and laptop sales records across 16 source columns. It uses pandas to clean and summarize the records and Matplotlib and seaborn to visualize the results.

## What the notebook does

- Marks missing processor and SSD entries as not applicable where appropriate and converts memory and storage sizes to numeric values.
- Calculates revenue as unit price × units sold and processing time as the number of days between inward and dispatch dates.
- Classifies orders of five or more units as bulk and smaller orders as retail.
- Compares revenue by product, brand, processor, customer location, and quarter, and examines bulk and retail orders.
- Exports the processed records to `mobile_sales_cleaned_processed.xlsx`.

## One finding

Laptop and mobile phone revenue were nearly equal in this dataset: approximately 14.19 billion and 14.09 billion, respectively, in the dataset's price units.

## Run locally

The notebook metadata lists Python 3.11.9. Install the packages with `python -m pip install -r requirements.txt`. From a Jupyter session, open `sales_analysis.ipynb`. To rerun it, place a copy of `mobile_sales_data.xlsx` beside the notebook. The input sheet must be named `mobile & Laptops sales_data`. Then run the cells in order. If the workbook is not included here, a local copy of the source data is required to reproduce the results.
