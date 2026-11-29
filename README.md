# Coffee-Sales
Interactive Power BI dashboard analyzing coffee shop sales across products, stores, and time to uncover revenue trends and top performers
# ☕ Coffee Sales Analysis – Power BI Dashboard

An interactive Power BI dashboard that analyzes coffee shop transaction data to surface sales performance, product trends, and store-level insights.

## 📌 Project Overview
This project explores transactional sales data from a coffee shop chain across multiple store locations. The goal is to turn raw transaction records into clear, actionable insights on revenue, product demand, and peak sales periods.

## 📂 Dataset
A single flat table (`Coffee Sales`) with the following fields:

| Column | Description |
|---|---|
| transaction_id | Unique ID for each transaction |
| transaction_date | Date of purchase |
| transaction_time | Time of purchase |
| transaction_qty | Quantity sold |
| store_id | Store identifier |
| store_location | Store location name |
| product_id | Unique product identifier |
| product_category | High-level product category |
| product_type | Product type within category |
| product_detail | Specific product name/variant |
| unit_price | Price per unit |

## 🛠️ Tools & Techniques
- **Power BI Desktop** – data modeling, visuals, and dashboard design
- **Power Query** – data cleaning and transformation
- **DAX** – calculated columns, measures, and a dedicated Date table
- **Data modeling** – relationship between the Date table and sales data

## 📊 Key Metrics (KPIs)
- Total Revenue
- Total Quantity Sold
- Total Transactions
- Average Order Value
- Month-over-Month growth

## 📈 Dashboard Insights
- Sales trends by month, day, and hour
- Top-selling product categories and product types
- Store location performance comparison
- Peak hours and busiest days of the week

## 🚀 How to Use
1. Clone or download this repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. If prompted, refresh the data source to point to the dataset in the `/data` folder.
4. Explore the dashboard using the slicers and filters.

## 📁 Repository Structure
