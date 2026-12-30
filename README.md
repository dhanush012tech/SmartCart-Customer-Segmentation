# 🛒 SmartCart – Intelligent Customer Segmentation Using Machine Learning

## 📌 Project Overview

SmartCart is an intelligent customer segmentation system developed using Unsupervised Machine Learning techniques. The project aims to identify different customer groups based on their purchasing behaviour, spending patterns, demographics, and engagement levels.

The system analyses historical customer data and groups customers into meaningful clusters, helping businesses understand their customers better and make data-driven marketing decisions.

## 🎯 Problem Statement

SmartCart is a growing e-commerce platform serving customers across multiple countries. The company has collected extensive customer data consisting of **2,240 customer records and 22 attributes**, including demographics, purchase behaviour, website activity, and campaign responses.

Currently, the company follows generic marketing and engagement strategies for all customers without understanding their individual behavioural patterns.

This results in:
- Inefficient marketing campaigns.
- Missed opportunities to retain high-value customers.
- Difficulty identifying potential customer churn.
- Lack of personalised customer engagement.

To address these challenges, this project develops an intelligent customer segmentation system using Unsupervised Machine Learning and clustering algorithms.

## 🎯 Project Objectives

- Analyse historical customer purchasing behaviour.
- Identify meaningful customer segments.
- Understand customer spending patterns.
- Identify high-value and low-engagement customers.
- Discover hidden patterns in customer behaviour.
- Support personalised marketing strategies.
- Improve customer retention and business decision-making.

## 📊 Dataset Description

The dataset contains **2,240 customer records and 22 attributes**.

Each row represents an individual customer and contains information about their demographics, purchasing behaviour, spending habits, and interaction with marketing campaigns.

The dataset includes information related to:

- Customer demographics.
- Income and household information.
- Purchase behaviour.
- Product spending patterns.
- Website and store purchases.
- Campaign acceptance and response.
- Customer engagement.

**Dataset File:** `smartcart_customers.csv`

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and clustering |
| Jupyter Notebook | Development and experimentation |

## ⚙️ Project Workflow

The project follows these major stages:

1. **Data Collection:** Load the customer dataset.
2. **Data Understanding:** Explore dataset structure, attributes, and statistical information.
3. **Data Preprocessing:** Handle missing values, duplicates, and inconsistent data.
4. **Exploratory Data Analysis (EDA):** Analyse customer demographics, purchasing behaviour, and spending patterns.
5. **Feature Engineering:** Prepare relevant features for customer segmentation.
6. **Feature Scaling:** Scale numerical features to ensure consistent contribution during clustering.
7. **Clustering:** Apply unsupervised machine learning techniques to group similar customers.
8. **Cluster Evaluation:** Evaluate clustering quality and identify suitable customer groups.
9. **Customer Profiling:** Analyse the characteristics of each customer segment.
10. **Business Insights:** Generate insights to support personalised marketing and customer retention.

## 🤖 Machine Learning Approach

This project uses **Unsupervised Machine Learning**, which identifies hidden patterns in customer data without requiring predefined customer labels.

Clustering algorithms are used to group customers based on similarities in their characteristics and purchasing behaviour.

The clustering algorithms and evaluation techniques implemented are available in the Jupyter Notebook.

## 💡 Business Applications

The customer segmentation system can help SmartCart:

- **Personalised Marketing:** Develop targeted marketing campaigns for different customer groups.
- **Customer Retention:** Identify customers with low engagement and potential churn risk.
- **Customer Loyalty:** Understand and improve customer loyalty.
- **Revenue Optimization:** Identify high-value customers and improve marketing investments.
- **Product Recommendations:** Suggest relevant products based on customer purchasing behaviour.
- **Business Strategy:** Make informed decisions using customer behaviour insights.

## 📁 Project Structure

```text
SmartCart_customers_clustering/
│
├── smartcart_customers.csv
├── smartcart.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/dhanush012tech/SmartCart-Customer-Segmentation.git
```

### 2. Navigate to the Project Directory

```bash
cd SmartCart-Customer-Segmentation
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Project

Open `smartcart.ipynb` and execute the notebook cells sequentially to perform data analysis and customer segmentation.

## 🔮 Future Enhancements

- Develop an interactive customer segmentation dashboard.
- Integrate customer churn prediction.
- Implement personalised product recommendation systems.
- Build a web application for real-time customer segmentation.
- Integrate customer segmentation with business intelligence tools.
- Develop automated marketing recommendations for different customer groups.

## 📌 Conclusion

The SmartCart Customer Segmentation project demonstrates how Unsupervised Machine Learning can be used to discover hidden customer behaviour patterns and group customers into meaningful segments.

By understanding customer characteristics and purchasing behaviour, businesses can improve marketing efficiency, strengthen customer relationships, and make data-driven decisions.

---

⭐ If you find this project useful, consider giving this repository a star!