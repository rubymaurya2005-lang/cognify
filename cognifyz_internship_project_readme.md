# Cognifyz Technologies - Data Analysis Internship Project

## 📌 Overview
This repository contains the completed tasks and analysis for my Data Analysis / Data Science Internship at **Cognifyz Technologies**. The project focuses on performing comprehensive **Exploratory Data Analysis (EDA)** and visualizing a restaurant dataset to uncover key business insights, statistical trends, pricing distributions, and geographic clustering patterns.

## 📂 Project Structure
```text
├── cognifyz dataset.xls                    # Raw dataset containing restaurant details
├── cognifyz.ipynb                          # Jupyter Notebook with data cleaning, detailed EDA, and visualizations
├── price_range_distribution.png            # Visualization of restaurant price range distribution
├── restaurant_geographic_clustering.png    # Geospatial clustering map of restaurants
└── readme.md                               # Project documentation
```

## 🎯 Key Objectives & Tasks Completed

1. **Data Cleaning & Preprocessing:**
   * Loaded and inspected `cognifyz dataset.xls` to check data types, shape, and structure.
   * Handled missing values, duplicates, and formatted columns for accurate analysis in `cognifyz.ipynb`.

2. **Exploratory Data Analysis (EDA):**
   * **Univariate & Bivariate Analysis:** Examined distributions of key features such as aggregate ratings, votes, average cost for two, and cuisine types.
   * **Statistical Summaries:** Computed descriptive statistics (mean, median, standard deviation, quartiles) to identify outliers and central tendencies.
   * **Correlation & Trend Analysis:** Investigated relationships between customer ratings, voting patterns, online delivery availability, and table booking options.

3. **Price Range Analysis:**
   * Analyzed the distribution of restaurants across various price brackets.
   * Generated `price_range_distribution.png` to highlight the most common pricing tiers and customer affordability trends.

4. **Geographic Clustering & Location Analysis:**
   * Mapped restaurant coordinates (latitude and longitude) to identify high-density food hubs and regional distribution.
   * Visualized the spatial patterns in `restaurant_geographic_clustering.png`.

## 🛠️ Technologies & Libraries Used
* **Language:** Python 3.x
* **Environment:** Jupyter Notebook (`cognifyz.ipynb`)
* **Data Manipulation & EDA:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`

## 📊 Visualizations Included

### 1. Price Range Distribution
![Price Range Distribution](price_range_distribution.png)
*Shows the breakdown of restaurants categorized by their price range tiers.*

### 2. Restaurant Geographic Clustering
![Restaurant Geographic Clustering](restaurant_geographic_clustering.png)
*Illustrates the geographical spread and clustering of restaurants across different regions.*

## 🚀 How to Run the Project

1. **Clone the repository:**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. **Install required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook cognifyz.ipynb
   ```

4. Run all cells in the notebook to reproduce the EDA, statistical insights, and visual plots.

## 👤 Author
* **Name:** [Ruby Mayrya]
* **Role:** Data Analysis Intern at Cognifyz Technologies
* **LinkedIn:** [www.linkedin.com/in/ruby-maurya-965155288]
* **GitHub:** [https://github.com/rubymaurya2005-lang]