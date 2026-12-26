# 🍽️ Zomato Data Analysis | Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on Zomato restaurant data to understand customer preferences, restaurant trends, ratings, and online/offline ordering patterns.

Using Python and data visualization libraries, I explored the dataset to identify meaningful insights and answer important business questions that can help understand restaurant performance and customer behavior.

## 🎯 Project Objectives

- Analyze different types of restaurants listed on Zomato.
- Identify restaurant categories receiving the highest customer votes.
- Understand the distribution of restaurant ratings.
- Explore approximate spending patterns of couples.
- Compare ratings for online and offline orders.
- Analyze online and offline ordering trends across restaurant categories.

## 🛠️ Technologies & Libraries Used

- **Python** – Data analysis and processing
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

## 📊 Analysis & Key Insights

### 1. Restaurant Type Analysis
Analyzed the distribution of different restaurant types to identify the most common category.

**Finding:** Dining restaurants represent the majority of restaurant listings in the dataset.

### 2. Customer Votes Analysis
Grouped restaurant data by category and calculated the total customer votes for each type.

**Finding:** Dining restaurants received the highest number of customer votes.

### 3. Restaurant Rating Distribution
Visualized restaurant ratings using a histogram to understand customer rating patterns.

**Finding:** Most restaurants received ratings between 3.5 and 4.0.

### 4. Approximate Spending by Couples
Analyzed the approximate cost for two people to understand customer spending preferences.

**Finding:** Restaurants with an approximate cost of ₹300 were the most common choice in the dataset.

### 5. Online vs Offline Order Ratings
Used a box plot to compare restaurant ratings based on online and offline ordering.

**Finding:** Online orders generally received higher ratings compared to offline orders.

### 6. Online vs Offline Orders by Restaurant Type
Created a pivot table and heatmap to compare ordering patterns across different restaurant categories.

**Finding:** Dining restaurants primarily received offline orders, whereas cafes showed a preference for online orders.

## 📈 Visualizations

The project includes:
- Count Plot
- Line Plot
- Histogram
- Box Plot
- Heatmap

These visualizations help identify patterns and communicate insights effectively.

## 📂 Project Structure

```text
Zomato-Data-Analysis/
│
├── zomato_EDA_project.ipynb
├── zomato_data.csv
└── README.md
```

## 🚀 How to Run This Project

1. Clone this repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd Zomato-Data-Analysis
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `zomato_EDA_project.ipynb` and run the cells.

**Note:** Keep `zomato_data.csv` in the same directory as the notebook.

## 💡 What I Learned

- Data cleaning and preprocessing using Pandas.
- Handling and converting column data types.
- Grouping and aggregating datasets.
- Creating pivot tables for data analysis.
- Performing Exploratory Data Analysis (EDA).
- Building meaningful visualizations using Matplotlib and Seaborn.
- Extracting business insights from raw data.

## 👨‍💻 Author

**Rohit Balaji Satpute**

M.Tech Data Science | Defence Institute of Advanced Technology (DIAT), Pune

**Areas of Interest:** Data Science | Data Analytics | Machine Learning

---

⭐ If you find this project interesting, feel free to explore the notebook!
