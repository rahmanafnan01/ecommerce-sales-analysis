# Brazilian E-Commerce Sales Analysis

## Project Overview

This project focuses on analyzing the Brazilian E-Commerce Public Dataset by Olist using Python. The main goal is to explore e-commerce sales data, identify customer purchasing patterns, understand product performance, and discover trends in sales and orders.

The project includes data cleaning, data exploration, data analysis, and interactive data visualization. I used Python libraries to transform raw data into meaningful insights and created an interactive dashboard to present the results.

## Objectives

- Clean and prepare raw e-commerce datasets for analysis.
- Explore sales and order trends over time.
- Identify the best-performing product categories.
- Understand customer distribution across Brazilian states.
- Analyze one-time and repeat customer purchasing patterns.
- Build an interactive dashboard to communicate key findings.

## Dataset

**Dataset:** Brazilian E-Commerce Public Dataset by Olist

**Source:** [Kaggle – Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains information about Brazilian e-commerce orders, customers, products, sellers, payments, and reviews.

The project uses the following datasets:

- Orders
- Customers
- Order Items
- Products
- Payments
- Reviews
- Sellers

## Tools and Technologies

- **Python** – Main programming language
- **Pandas** – Data cleaning and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive charts and dashboard
- **Jupyter Notebook** – Data analysis environment

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preparation
3. Date conversion and feature creation
4. Sales and revenue analysis
5. Monthly order trend analysis
6. Product category analysis
7. Customer location analysis
8. Customer purchasing pattern analysis
9. Interactive dashboard development

## Key Performance Indicators (KPIs)

The analysis produced the following key results:

| Metric | Result |
|---|---:|
| Total Revenue | R$ 13,591,643.70 |
| Total Orders | 98,666 |
| Average Order Value (AOV) | R$ 137.75 |
| Repeat Customer Rate | 3.12% |
| Total Unique Customers | 96,096 |
| Repeat Customers | 2,997 |
| One-Time Customers | 93,099 |

*Note: Revenue represents the sum of product prices and does not include freight charges. AOV is calculated using product revenue divided by the number of unique orders.*

## Key Findings and Business Insights

### 1. Monthly Sales and Order Trends

The monthly analysis helped identify changes in sales revenue and order volume over time.

November 2017 recorded the highest monthly revenue, approximately R$ 1,010,271.37, and also the highest number of orders, with 7,544 orders. December 2016 recorded the lowest activity, with only one order and R$ 10.90 in revenue.

This shows that sales activity increased significantly during the observed period, with November 2017 being the strongest month in the dataset.

### 2. Product Category Performance

The product category analysis identified the categories generating the highest revenue.

The **Beauty and Health (beleza_saude)** category generated the highest revenue, approximately R$ 1,258,681.34. It was followed by Watches and Gifts (relogios_presentes), with R$ 1,205,005.68, and Bed, Bath and Table (cama_mesa_banho), with R$ 1,036,988.68.

However, the category with the highest number of items sold was Bed, Bath and Table, with 11,115 items, followed by Beauty and Health, with 9,670 items.

This indicates that the category generating the highest revenue is not necessarily the category selling the highest number of items. Product prices and purchasing quantities can influence overall revenue.

### 3. Customer Geographic Distribution

The customer location analysis showed that São Paulo (SP) had the largest customer base, with 41,746 customers.

Rio de Janeiro (RJ) ranked second with 12,852 customers, followed by Minas Gerais (MG), with 11,635 customers.

These findings indicate that customer activity was concentrated in Brazil's southeastern states, particularly São Paulo. This information can help businesses understand their main customer markets and consider regional marketing and delivery strategies.

### 4. Customer Purchasing Patterns

Customer purchasing behavior was analyzed using unique customer identifiers rather than individual order-specific customer IDs.

The analysis identified 96,096 unique customers. Among them, 93,099 customers placed only one order, while 2,997 customers placed more than one order.

The repeat customer rate was approximately **3.12%**, meaning that most customers in the dataset made only one purchase.

This suggests an opportunity for businesses to improve customer retention through loyalty programs, personalized offers, and better customer engagement.

### 5. Order Status Distribution

The order status analysis showed that 96,478 orders were successfully delivered, representing approximately 97.02% of all recorded orders.

Other order statuses included shipped, canceled, unavailable, invoiced, processing, created, and approved.

The high proportion of delivered orders indicates that most recorded orders reached the delivered status. However, canceled and unavailable orders may require further investigation to understand possible operational issues.

## Interactive Dashboard

An interactive Plotly dashboard was created to bring the main findings together in one place.

The dashboard includes:

- Total Revenue
- Total Orders
- Average Order Value
- Repeat Customer Rate
- Monthly Revenue Trends
- Monthly Order Trends
- Order Status Distribution
- Top 10 Product Categories by Revenue
- Top 10 Customer States
- One-Time vs. Repeat Customers

The interactive charts allow users to explore the results and inspect values through hover interactions.

**View the dashboard:** [Open Interactive Dashboard](dashboard/ecommerce_dashboard.html)

## Project Structure

```text
ecommerce-sales-analysis/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── ecommerce_sales_analysis.ipynb
│
├── dashboard/
│   └── ecommerce_dashboard.html
│
├── images/
│   └── dashboard_preview.png
│
├── requirements.txt
│
└── README.md
```

## How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/ecommerce-sales-analysis.git
```

2. Open the project folder:

```bash
cd ecommerce-sales-analysis
```

3. Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows:

```bash
.venv\Scripts\activate
```

4. Install the required libraries:

```bash
pip install -r requirements.txt
```

5. Download the dataset from Kaggle and place the extracted CSV files inside the `data` folder.

6. Open Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `notebooks/ecommerce_sales_analysis.ipynb` and run the cells.

You can also open the HTML dashboard directly in a web browser without running the notebook.

## Learning Outcomes

Through this project, I gained practical experience in:

- Working with multiple real-world datasets.
- Cleaning and preparing data using Pandas.
- Converting date columns and creating time-based features.
- Combining datasets using merge operations.
- Performing exploratory data analysis (EDA).
- Grouping, aggregating, and analyzing business data.
- Identifying sales and customer trends.
- Creating interactive visualizations using Plotly.
- Presenting analytical findings through a dashboard.

## Future Improvements

- Perform sentiment analysis on customer reviews.
- Explore customer satisfaction using review scores.
- Analyze delivery performance and delays.
- Develop a dashboard with interactive filters.
- Build additional customer segmentation analysis.

## Conclusion

This project provided an opportunity to work with a real-world e-commerce dataset and apply data analysis techniques to understand business performance. The analysis revealed important patterns in revenue, product categories, customer distribution, and purchasing behavior.

The findings highlight the importance of understanding both sales performance and customer retention. The interactive dashboard makes these findings easier to explore and communicate.

This project represents my practical learning journey in data analysis, Python, and data visualization.

---

**Project:** Brazilian E-Commerce Sales Analysis  
**Tools:** Python, Pandas, NumPy, Plotly, Jupyter Notebook  
**Dataset:** Olist Brazilian E-Commerce Public Dataset  
**Author:** Afnan Rahman