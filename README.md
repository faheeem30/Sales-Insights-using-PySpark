Sales Insights ETL Pipeline (PySpark)

This project demonstrates the process sales data and generate business insights.

## Features
- Data ingestion from CSV
- Data cleaning (null removal, duplicates)
- Feature engineering (`total_amount`)
- Aggregations for business insights
- Top products and country-wise sales analysis

## Tech Stack
- Python
- PySpark
- Pandas (optional)
- Jupyter Notebook

## Dataset
- Input: `sales_1000_rows.csv`
- Columns: sale_id, product, price, quantity, country, date

## ETL Process
1. Extract data from CSV
2. Clean data (remove nulls & duplicates)
3. Transform data by adding `total_amount`
4. Load insights using aggregations

## Insights Generated
- Total sales per country
- Top 5 products by revenue

## 📸 Output Screenshots
<img width="721" height="850" alt="image" src="https://github.com/user-attachments/assets/673ee3ba-4fd3-447f-aab2-b277caa23851" />


###  Raw Data
<img width="572" height="522" alt="image" src="https://github.com/user-attachments/assets/1d0e1f7f-83eb-4569-92b6-e65a2750e914" />


### Cleaned Data
<img width="707" height="370" alt="image" src="https://github.com/user-attachments/assets/3d47203e-16e4-47de-9335-6926cb49971c" />


### Country Sales
<img width="439" height="285" alt="image" src="https://github.com/user-attachments/assets/64e00a8f-dbaf-4772-acbd-2f01b0444075" />


### Top Products
<img width="434" height="260" alt="image" src="https://github.com/user-attachments/assets/a196edfa-e337-4bea-9428-77a74e6d494e" />
