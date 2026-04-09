# 🧠 Customer Personality Analysis (Customer Segmentation)

## 📌 Overview
Customer Personality Analysis is a data science project that segments customers based on their behavior, spending patterns, and demographics. The goal is to help businesses understand different customer groups and enable targeted marketing strategies.

---

## 🎯 Objective
- Identify different types of customers
- Understand customer behavior and spending habits
- Improve marketing efficiency by targeting specific segments

---

## 📊 Dataset Description
The dataset contains:
- Demographics (Age, Income, Education, Marital Status)
- Spending behavior (Wines, Fruits, Meat, etc.)
- Purchase channels (Web, Store, Catalog)
- Customer engagement (Recency, Website visits)

---

## ⚙️ Project Workflow

### 1️⃣ Data Preprocessing
- Handled missing values
- Converted categorical variables
- Removed unnecessary columns

### 2️⃣ Exploratory Data Analysis (EDA)
- Distribution analysis (Income, Spending)
- Customer behavior visualization
- Correlation analysis

### 3️⃣ Feature Engineering
- Total_Spend (sum of all product categories)
- Total_Kids (children + teenagers)
- Age from birth year

### 4️⃣ Clustering Models
- K-Means Clustering
- Hierarchical Clustering

### 5️⃣ Model Evaluation
- Silhouette Score
- Davies-Bouldin Score

### 6️⃣ Cluster Interpretation
- Cluster 0 → Budget Customers
- Cluster 1 → Regular Customers
- Cluster 2 → High Value Customers
- Cluster 3 → Family-Oriented Customers

---

## 🚀 Deployment
- Built using Flask
- Simple UI for inputting customer details
- Predicts customer segment in real-time

---

## 🛠️ Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Flask

---

## 📌 Key Insights
- High-income customers tend to spend more
- Recency and engagement influence purchasing behavior
- Customer segmentation improves targeted marketing

---

## 📈 Future Improvements
- Add real-time database integration
- Use advanced clustering (DBSCAN)
- Build interactive dashboard

---

## 👨‍💻 Author
Prasanna Nagarale
