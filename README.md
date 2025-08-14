📊 Sales Data Analysis - SQLite + Python Integration

> **Data Analyst Internship - Task 7**  
> Complete solution for extracting sales insights from SQLite database using Python

🎯 Project Overview

This project demonstrates how to:
- Create and populate a SQLite database with sample sales data
- Execute SQL queries within Python to extract business insights
- Visualize sales data using matplotlib charts
- Generate professional reports and dashboards

🛠️ Technologies Used

- **Python 3.x**
- **SQLite3** (built-in database)
- **Pandas** (data manipulation)
- **Matplotlib** (data visualization)
- **Jupyter Notebook** compatible




 📊 Features

 🗄️ Database Creation
- Automatically generates `sales_data.db` with **50 realistic sales records**
- Includes 8 different products (Laptop, Smartphone, Monitor, etc.)
- Sample data includes: product names, quantities, prices, dates, customers

 🔍 SQL Queries Implemented

Query 1: Product Sales Summary


 Query 2: Daily Sales Trends


 Query 3: Overall Business Metrics


 📈 Visualizations Generated

1. **Revenue by Product** - Bar chart showing top-performing products
2. **Quantity Sold by Product** - Volume analysis across product categories  
3. **Average Price by Product** - Pricing analysis and comparison
4. **Daily Revenue Trend** - Time series showing recent sales performance

📋 Sample Output

Database Statistics
- **Total Records**: 50 sales transactions
- **Products**: 8 different categories
- **Time Range**: Last 30 days
- **Customers**: 15 unique customers

Key Business Insights
- Top revenue-generating products
- Daily sales performance trends
- Average transaction values
- Product pricing analysis



🔧 Code Highlights

 Database Connection
```python
import sqlite3
conn = sqlite3.connect("sales_data.db")
```

SQL to Pandas Integration
```python
import pandas as pd
df = pd.read_sql_query(query, conn)
```

Data Visualization
```python
import matplotlib.pyplot as plt
df.plot(kind='bar', x='product', y='revenue')
plt.savefig("sales_chart.png")
```

📈 Business Impact

This analysis provides actionable insights for:
- **Product Performance**: Identify top revenue generators
- **Inventory Management**: Understand quantity patterns
- **Pricing Strategy**: Analyze price points across products
- **Sales Trends**: Monitor daily performance patterns

🤝 Contributing

Feel free to fork this repository and submit pull requests for:
- Additional SQL queries
- Enhanced visualizations
- Performance optimizations
- Extended sample data

📄 License

This project is open source and available under the [MIT License](LICENSE).

👨‍💻 Author

**A.S.S.V.SAI DURGA PRSAD**  
Data Analyst Intern  
📧 ssvsaidurgaprasadadapaka@gmail.com 

---

🌟 Key Learnings from This Task

1. **SQLite Integration**: Successfully connected Python to SQLite database
2. **SQL Proficiency**: Wrote complex GROUP BY queries with aggregations
3. **Data Analysis**: Extracted meaningful business insights from raw data
4. **Visualization Skills**: Created professional charts and dashboards
5. **Best Practices**: Implemented clean, documented, and reusable code

---

*This project was completed as part of the Data Analyst Internship program, demonstrating practical skills in database management, SQL querying, and data visualization using Python.*
