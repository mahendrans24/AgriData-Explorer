# 🌾 Agricultural Data Analysis Project
### ICRISAT District Level Data — India (1966–2017)

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![MySQL](https://img.shields.io/badge/MySQL-8.x-orange?logo=mysql)
![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-green?logo=pandas)

---

## 📋 Project Overview

An end-to-end agricultural data analytics platform built using **ICRISAT District Level Data** covering Indian crop production from **1966 to 2017**.

The platform serves three key user groups:
- 🌾 **Farmers** — Explore crop production and yield data to make informed decisions
- 🏛️ **Policymakers** — Assess regions with low productivity and allocate resources
- 🔬 **Researchers** — Analyze impact of climate, soil, and irrigation on crop yields

---

## 📊 Dataset Information

| Detail | Information |
|--------|-------------|
| Source | ICRISAT (International Crops Research Institute for Semi-Arid Tropics) |
| Total Rows | 16,146 |
| Total Columns | 80 |
| Years Covered | 1966 to 2017 (52 years) |
| States | 20 Indian States |
| Districts | 311 Districts |
| Missing Values | 13,132 values (-1) replaced with NaN |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| Python | Data Cleaning & EDA |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Chart Visualization |
| Seaborn | Statistical Charts |
| MySQL | Database Storage |
| MySQL Connector | Python → MySQL Connection |
| Power BI Desktop | Interactive Dashboard |

---

## 📁 Project Structure

```
AgriData/
│
├── 📄 ICRISAT-District Level Data.csv     ← Original raw dataset
├── 📄 cleaned_agri_data.csv               ← Cleaned dataset
│
├── 📄 cereals.csv                         ← Cereals long format table
├── 📄 pulses.csv                          ← Pulses long format table
├── 📄 oilseeds.csv                        ← Oilseeds long format table
├── 📄 cash_crops.csv                      ← Cash crops long format table
├── 📄 vegetables.csv                      ← Vegetables long format table
├── 📄 year_dim.csv                        ← Year dimension table
│
├── 📓 01_data_cleaning.ipynb              ← Data cleaning notebook
├── 📓 02_eda_visualizations.ipynb         ← EDA & charts notebook
├── 📓 03_sql_database.ipynb               ← MySQL database notebook
│
├── 📊 AgriData_Dashboard.pbix             ← Power BI dashboard
│
└── 📄 README.md                           ← Project documentation
```

---

## 🔄 Project Workflow

```
Step 1 → Load Dataset (16,146 rows, 80 columns)
Step 2 → Data Cleaning (Python)
Step 3 → EDA & Visualizations (16 Charts)
Step 4 → SQL Database Design & Loading
Step 5 → Power BI Dashboard (5 Pages)
Step 6 → Documentation & Presentation
```

---

## 🧹 Data Cleaning

Key cleaning steps performed:

1. **Replaced -1 values** with NaN (13,132 missing values)
2. **Converted units** from 1000 tons → Million Tons
3. **Converted data types** from numpy.int64 → Python int
4. **Replaced NaN with None** for MySQL compatibility
5. **Saved cleaned file** as cleaned_agri_data.csv

```python
# Key cleaning code
agri_data = pd.read_csv("ICRISAT-District Level Data.csv")
agri_data.replace(-1, np.nan, inplace=True)
agri_data = agri_data.astype(object).where(pd.notnull(agri_data), None)
agri_data.to_csv("cleaned_agri_data.csv", index=False)
```

---

## 📈 EDA — 16 Charts Created

| # | Chart | Type |
|---|-------|------|
| 1 | Top 7 Rice Production States | Bar Chart |
| 2A | Top 5 Wheat Producing States | Bar Chart |
| 2B | Wheat Production Percentage | Pie Chart |
| 3 | Oilseed Production Top 5 States | Bar Chart |
| 4 | Top 7 Sunflower Production States | Bar Chart |
| 5 | India Sugarcane Production 50 Years | Line Chart |
| 6 | Rice vs Wheat Production 50 Years | Line Chart |
| 7 | Rice Production by WB Districts | Bar Chart |
| 8 | Top 10 Wheat Production Years UP | Bar Chart |
| 9 | Millet Production 50 Years | Line Chart |
| 10 | Sorghum Kharif & Rabi by Region | Bar Chart |
| 11 | Top 7 Groundnut Production States | Bar Chart |
| 12 | Soybean Production & Yield | Bar Chart |
| 13 | Oilseed Production Major States | Bar Chart |
| 14 | Impact of Area on Production | Scatter Plot |
| 15 | Rice vs Wheat Yield Across States | Bar Chart |

---

## 🗄️ SQL Database Design

**Database:** `agri_data`

| Table | Type | Purpose |
|-------|------|---------|
| district_state_info | Master | District & state information |
| year_info | Master | Year dimension (1966-2017) |
| crop_production_data | Main | All crop production data |
| oilseeds_production_data | Main | All oilseed production data |
| horticulture_data | Main | Fruits & vegetables area data |

```python
# Data loading using executemany()
cursor_mysql.executemany(query, data.values.tolist())
conn_mysql.commit()
```

---

## 📊 Power BI Dashboard — 5 Pages

| Page | Title | Charts |
|------|-------|--------|
| 1 | Top Productions | Top 7 Groundnut, Sunflower, Soybean, Wheat, Oilseeds, Rice |
| 2 | Regional & Seasonal Analysis | Rice WB Districts, Top 10 Wheat UP, Wheat Pie, Kharif & Rabi |
| 3 | Crop Yield & Efficiency | Scatter Plot, Rice vs Wheat Yield |
| 4 | Long Term Trends | Millet, Rice & Wheat, Sugarcane 50 Years |
| 5 | Growth Dashboard | KPI Cards, Story Buttons, Slicers, Map, Insights |

### Interactive Story Dashboard
Page 5 features 4 interactive story buttons:
- 📘 **Story 1** — Overall Picture (Production 2.6x growth)
- 📗 **Story 2** — Growth Story (Wheat fastest growing)
- 📙 **Story 3** — Efficiency Story (Punjab best yield)
- 📕 **Story 4** — Regional Story (WB top rice state)

---

## 💡 Key Insights

| Insight | Value |
|---------|-------|
| Total Production Growth | 2.6x (1966-2017) |
| Fastest Growing Crop | Wheat |
| Highest Yield Crop | Sugarcane |
| Most Diversified State | Uttar Pradesh |
| Best Decade | 1980s (Green Revolution) |
| Yield Gap | 4x (Punjab vs Rajasthan) |
| Most Improved State | Andhra Pradesh |
| Top Rice State | West Bengal |
| Top Wheat State | Uttar Pradesh |
| Top Oilseed State | Madhya Pradesh |

---

## 🎯 Recommendations

### For Farmers 🌾
- Diversify from Rice & Wheat to Pulses and Oilseeds
- Study Punjab's high-yield farming model
- Soybean shows exceptional growth potential

### For Policymakers 🏛️
- Pulse production declining — urgent intervention needed
- Focus subsidies on low-yield states (Rajasthan, North East)
- Invest in oilseed self-sufficiency programs

### For Researchers 🔬
- Study 4x yield gap between Punjab and Rajasthan
- Analyze Andhra Pradesh's cross-crop improvement model
- Research new crop varieties for low-performing regions

---

## ⚙️ How to Run

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/agri-data-analysis.git
cd agri-data-analysis
```

### 2. Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn mysql-connector-python
```

### 3. Run Notebooks in Order
```
01_data_cleaning.ipynb
02_eda_visualizations.ipynb
03_sql_database.ipynb
```

### 4. Open Power BI Dashboard
```
Open AgriData_Dashboard.pbix in Power BI Desktop
Update CSV file paths if needed
```

---

## 📝 Notes

- Replace MySQL password in `03_sql_database.ipynb` with your own
- Update CSV file paths to match your local directory
- Power BI requires CSV files to be loaded from local path

---

## 👨‍💻 Author

**Mahendran S**
Agricultural Data Analysis Project — March 2026