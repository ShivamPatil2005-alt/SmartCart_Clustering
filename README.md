# SmartCart Clustering: Customer Segmentation

An end-to-end unsupervised machine learning project that analyzes customer spending behavior and segments shoppers into distinct, actionable groups using **K-Means Clustering**, the **Elbow Method**, **Silhouette Scoring**, and **PCA** for visualization.

---
## 📌 Project Overview

Understanding customer segments helps businesses personalize marketing campaigns, optimize product recommendations, and improve retention. In this project, raw customer data (`smartcart_customers.csv`) is preprocessed, scaled, clustered, and visualized to uncover meaningful purchasing patterns across different shopper profiles.

## 🚀 Key Highlights

- **Data Preprocessing & Exploration:** Handled missing values, outliers, and feature scaling to ensure accurate distance-based clustering.
- **Optimal Cluster Selection:** Combined the **Elbow Method** (inertia / WCSS) with **Silhouette Score** analysis to statistically determine the optimal number of clusters($K$) .
- **Customer Segmentation (K-Means):** Applied K-Means clustering to group customers into distinct spending and demographic segments.
- **Dimensionality Reduction (PCA):** Used **Principal Component Analysis (PCA)** to reduce multi-dimensional customer features into 2D/3D space for clear visual inspection of cluster separation.
- **Business Insights:** Translated cluster centroids into interpretable customer personas to support targeted business decisions.

---

## 📂 Repository Structure

```text
SmartCart_Clustering/
├── SmartCart_Clustering.ipynb   # Main Jupyter Notebook (EDA, preprocessing, clustering, PCA, insights)
├── smartcart_customers.csv      # Customer dataset
└── README.md                    # Project documentation
