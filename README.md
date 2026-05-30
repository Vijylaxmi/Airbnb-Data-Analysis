# 🏠 Airbnb Listings — Data Analysis Project

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=for-the-badge&logo=jupyter)

> An Exploratory Data Analysis (EDA) project performed on an Airbnb listings dataset — analyzing price distributions, room types, neighborhood trends, and review activity over time.

---

## 📌 Project Overview

This project dives deep into Airbnb listing data to uncover patterns and insights about:
- How listing prices are distributed
- Which room types are most common
- Which neighborhoods have the most listings
- How price varies by room type
- How review activity has changed over time

---

## 📂 Dataset

**File:** `Airbnbprojectcompressed_data.csv`

| Column | Description |
|---|---|
| `NAME` | Name of the listing |
| `host name` | Name of the host |
| `neighbourhood group` | Broad neighborhood/borough |
| `room type` | Type of room (Entire home, Private room, etc.) |
| `price` | Nightly price in USD |
| `service fee` | Additional service fee in USD |
| `reviews per month` | Average monthly reviews |
| `last review` | Date of the most recent review |
| `house_rules` | House rules *(dropped during cleaning)* |
| `license` | License info *(dropped during cleaning)* |

---

## 🛠️ Libraries Used

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```

---

## 🔍 Data Cleaning & Preprocessing

The following steps were applied to prepare the data for analysis:

- **Date Conversion:** `last review` was converted to datetime format using `errors='coerce'`
- **Missing Values Handled:**
  - `reviews per month` → filled with `0`
  - `last review` → filled with the minimum available date
  - Rows with missing `NAME` or `host name` were dropped
- **Irrelevant Columns Dropped:** `house_rules` and `license` were removed
- **Price Formatting:** Dollar signs (`$`) and commas were stripped from `price` and `service fee`, then converted to float
- **Duplicates Removed:** All duplicate rows were dropped

---

## 📊 Exploratory Data Analysis (EDA)

### Q1. What is the distribution of listing prices?
A histogram with KDE was plotted to show how prices are spread. Most listings are concentrated at lower price ranges, with a long right tail indicating some very high-priced listings.

### Q2. How are different room types distributed?
A count plot reveals the frequency of each room type — such as *Entire home/apt*, *Private room*, and *Shared room* — across all listings.

### Q3. How are listings distributed across neighborhoods?
A horizontal count plot shows which neighborhood groups have the most Airbnb listings, ordered from highest to lowest count.

### Q4. What is the relationship between price and room type?
A box plot compares price ranges across room types, clearly showing that *Entire home/apt* listings tend to command higher prices than private or shared rooms.

### Q5. How has the number of reviews changed over time?
A line chart grouped by month shows how review activity has trended over time, helping identify periods of high and low booking demand.

---

## 📈 Visualizations

All visualizations were built using **Seaborn** and **Matplotlib**:

- Price Distribution — Histogram with KDE
- Room Type Distribution — Count Plot
- Listings by Neighbourhood Group — Horizontal Count Plot
- Price vs. Room Type — Box Plot
- Reviews Over Time — Line Chart

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/airbnb-data-analysis.git
   cd airbnb-data-analysis
   ```

2. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. Place the `Airbnbprojectcompressed_data.csv` dataset in the project folder.

4. Launch the notebook:
   ```bash
   jupyter notebook air_bnb_projectDA.ipynb
   ```

---

## 📁 Project Structure

```
airbnb-data-analysis/
│
├── air_bnb_projectDA.ipynb          # Main analysis notebook
├── Airbnbprojectcompressed_data.csv # Dataset (add manually)
└── README.md                        # Project documentation
```

---

## 🙋‍♀️ Author

**[ VIJAY LAXMI ]**  
📧 [vijaylaxmi1130@gmail.com]  
🔗 [LinkedIn Profile](https://www.linkedin.com/in/vijaylaxmi-mani-40a381229/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
