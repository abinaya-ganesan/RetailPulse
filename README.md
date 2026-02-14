# 🛒 RetailPulse — Sales Intelligence Dashboard

## 📌 Overview
RetailPulse is an end-to-end sales analytics project built entirely in Python.
It generates a realistic retail dataset using NumPy, performs data analysis
using Pandas, and produces professional visualizations using Matplotlib and Seaborn.

---

## 🛠️ Technologies Used
| Library | Purpose |
|---|---|
| NumPy | Data generation, statistical calculations, anomaly detection |
| Pandas | Data manipulation, groupby aggregations, filtering |
| Matplotlib | Line chart, pie chart, histogram |
| Seaborn | Bar chart, scatter plot, heatmap |

---

## 📊 Key Insights
- **Electronics** is the top revenue category driven by high unit prices
- **Beauty** has the highest profit margin at ~45%
- **North** region leads all regions in total annual revenue
- Revenue dips mid-year (Jun–Jul) and recovers strongly from October
- Anomaly detection flagged unusual sales days using Z-score analysis

---

## 📸 Dashboard Preview

### Monthly Revenue Trend
![Sales Trend](sample_output/sales_trend.png)

### Revenue by Region
![Regional Analysis](sample_output/regional_analysis.png)

### Product Category Breakdown
![Product Breakdown](sample_output/product_breakdown.png)

### Anomaly Detection
![Anomaly Detection](sample_output/anomaly_detection.png)

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/your-username/RetailPulse.git
cd RetailPulse
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Open the notebook
```bash
jupyter notebook RetailPulse.ipynb
```

4. Run all cells from top to bottom

---

## 📁 Project Structure
```
RetailPulse/
│
├── RetailPulse.ipynb         # Main Jupyter Notebook
├── retail_data.csv           # Generated dataset (7,300 rows)
├── requirements.txt          # Project dependencies
├── README.md                 # Project documentation
└── sample_output/
    ├── sales_trend.png
    ├── regional_analysis.png
    ├── product_breakdown.png
    ├── correlation.png
    └── anomaly_detection.png
```

---

## 👩‍💻 Author
Developed by Abinaya Ganesan.For any inquiries or support, feel free to reach out via email at abivishnu03@gmail.com.
