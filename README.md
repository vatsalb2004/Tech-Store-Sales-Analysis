# 🛒 Tech Store Sales Analysis

<img width="656" height="587" alt="image" src="https://github.com/user-attachments/assets/27bfe5f6-e624-4d34-bcf1-5cdba826c4cc" />
<img width="655" height="705" alt="image" src="https://github.com/user-attachments/assets/fba9ac70-ee68-4846-a64d-4bc270aa35c0" />
<img width="711" height="593" alt="image" src="https://github.com/user-attachments/assets/84d1a40b-b3a9-4b6f-9d9f-3c3865deb236" />
<img width="714" height="769" alt="image" src="https://github.com/user-attachments/assets/2a2f1ba9-b97c-45ff-a4d6-20ccf8b6ed0c" />
<img width="784" height="702" alt="image" src="https://github.com/user-attachments/assets/6326b4ed-a14e-4da4-afac-27ba41674c29" />


A comprehensive exploratory data analysis (EDA) of 12 months of sales data from a US-based tech electronics store. The project involves merging multiple data files, cleaning raw data, feature engineering, and answering key business questions through data visualization.

---

## 📁 Repository Structure

```
Tech-Store-Sales-Analysis/
│
├── README.md
├── tech_store_analysis.ipynb    # Main analysis notebook
└── images/
    ├── sales_per_month.png
    ├── sales_by_city.png
    ├── orders_by_hour.png
    └── products_sold.png
```

---

## 🎯 Objective

To analyse 12 months of transaction data from a tech store and answer the following business questions:

1. **What was the best month for sales?**
2. **Which city sold the most products?**
3. **What time should ads be displayed to maximise purchases?**
4. **What product sold the most and why?**

---

## 🛠️ Tools & Libraries Used

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data manipulation and cleaning |
| Matplotlib | Data visualization |
| Jupyter Notebook | Development environment |

---

## 🔄 Project Workflow

### 1. Data Collection & Merging
- Sales data was split across **12 separate monthly CSV files**
- Wrote a loop to automatically merge all files into a single unified dataframe of **185,000+ records**

### 2. Data Cleaning
- Identified and dropped rows with **NaN values**
- Removed corrupted/garbage rows from the Order Date column
- Converted columns to correct data types (numeric conversions for Quantity and Price)

### 3. Feature Engineering
Added new columns to enable deeper analysis:
- **Month** — extracted from Order Date
- **City** — extracted from Purchase Address
- **Sales** — calculated as `Quantity Ordered × Price Each`
- **Hour & Minute** — extracted from timestamp for time-based analysis

---

## 📊 Analysis & Key Findings

### 🗓️ 1. Best Month for Sales

<img width="655" height="705" alt="image" src="https://github.com/user-attachments/assets/6679ca95-b4aa-4ed3-a2b9-5693c8c6f94b" />


> **December** was the best month for sales with **$4,613,443** in revenue — driven by holiday season shopping.

---

### 🏙️ 2. City with Highest Sales

<img width="655" height="705" alt="image" src="https://github.com/user-attachments/assets/0b9e4e5e-9c47-48f5-97bb-a4b6581660db" />


> **San Francisco (CA)** recorded the highest sales at **$8.2M** — significantly ahead of all other cities, likely due to high tech adoption and population density.

---

### ⏰ 3. Best Time to Display Advertisements

<img width="711" height="593" alt="image" src="https://github.com/user-attachments/assets/8b80921d-5285-439d-acc3-dd12c09e4d9f" />


> Peak order times were **11AM–12PM** and around **7PM**. Ads should be displayed just before these windows to maximise customer purchase likelihood.

---

### 📦 4. Most Sold Product

<img width="784" height="702" alt="image" src="https://github.com/user-attachments/assets/72507078-6ea0-446d-8444-52693a37ef69" />


> **AAA Batteries (4-pack)** was the most sold product by volume. This is because:
> - Very low price point compared to other products
> - High demand as a power source for other electronic devices purchased in the store

---

## 💡 Business Insights Summary

| Business Question | Finding |
|---|---|
| Best month for revenue | December — $4.6M |
| Top performing city | San Francisco (CA) — $8.2M |
| Optimal ad timing | 11AM–12PM and 7PM |
| Highest volume product | AAA Batteries (4-pack) |

---

## 🚀 How to Run

1. Clone this repository
```bash
git clone https://github.com/vatsalb2004/Tech-Store-Sales-Analysis.git
```

2. Install required libraries
```bash
pip install pandas matplotlib jupyter
```

3. Open the notebook
```bash
jupyter notebook tech_store_analysis.ipynb
```

---

## 👤 Author

**Vatsal Baranwal**
📧 vtslbaranwal@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/vatsal-baranwal-3607a1251/)
🐙 [GitHub](https://github.com/vatsalb2004)
