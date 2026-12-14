# Customer Segmentation Using RFM Analysis & K-Means Clustering 🛍️

**Day 9/100 | 100 Days of Machine Learning Projects**

## Overview

This project uses unsupervised machine learning to group retail customers based on their historical purchasing behaviour.

Using RFM (Recency, Frequency, Monetary) Analysis and K-Means Clustering, the project identifies meaningful customer segments without predefined labels.

The objective is to understand customer behaviour and explore how businesses can use customer segmentation for personalized marketing, customer retention and targeted recommendations.

## Dataset

The project uses the Online Retail dataset, containing transactions recorded between December 1, 2010 and December 9, 2011.

| Dataset Information | Value |
|---|---:|
| Original transaction records | 541,909 |
| Original columns | 8 |
| Cleaned transaction records | 392,692 |
| Unique customers | 4,338 |
| RFM features | 3 |
| Training customers | 3,470 |
| Testing customers | 868 |

### Dataset Features

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## RFM Analysis

RFM analysis is a customer segmentation technique that evaluates customers based on three important factors.

| Feature | Description |
|---|---|
| Recency (R) | How recently a customer made a purchase |
| Frequency (F) | How frequently a customer makes purchases |
| Monetary (M) | How much a customer spends |

### Calculations

- **Recency:** Reference Date − Last Purchase Date
- **Frequency:** Number of distinct purchase invoices
- **Monetary:** Sum of Quantity × UnitPrice

The reference date is set to December 10, 2011, one day after the last recorded transaction.

## Project Workflow

1. Data loading and inspection
2. Handling missing values and duplicates
3. Removing cancelled transactions and non-positive quantities and prices
4. Feature engineering using RFM analysis
5. Customer-level train-test split
6. Exploratory Data Analysis (EDA)
7. Log transformation
8. Feature standardization
9. Elbow Method
10. Silhouette Score analysis
11. K-Means model training
12. Model evaluation on unseen customers
13. Customer segment profiling
14. Customer segment visualization
15. New customer prediction

## Data Preprocessing

### Log Transformation

The RFM features contain highly skewed distributions and extreme values.

Log transformation using `np.log1p()` helps reduce the influence of extreme values while retaining valuable customer information.

### Feature Scaling

Since K-Means is a distance-based algorithm, features with larger numerical values can dominate the clustering process.

StandardScaler is used to bring all three features onto comparable scales.

The scaler is fitted only on training data to prevent data leakage.

## Machine Learning Algorithm

### K-Means Clustering

K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters based on their distance from cluster centroids.

To determine a suitable number of clusters, two techniques were explored:

### Elbow Method

The Elbow Method compares inertia across different values of K to identify a point where adding more clusters provides diminishing improvements.

### Silhouette Score

The Silhouette Score measures how similar customers are to their own cluster compared to other clusters.

Its value ranges from -1 to 1:

- Close to 1: Well-separated clusters
- Close to 0: Overlapping clusters
- Negative values: Potentially incorrect cluster assignments

Different values of K from 2 to 10 were evaluated.

| Number of Clusters (K) | Training Silhouette Score |
|---:|---:|
| 2 | 0.4324 |
| 3 | 0.3357 |
| 4 | 0.3308 |
| 5 | 0.3171 |
| 6 | 0.3097 |
| 7 | 0.3068 |
| 8 | 0.2997 |
| 9 | 0.2785 |
| 10 | 0.2767 |

Based on the highest training Silhouette Score, **K = 2** was selected.

## Model Performance

**Algorithm:** K-Means Clustering

**Number of Clusters:** 2

| Evaluation Metric | Result |
|---|---:|
| Training Silhouette Score | 0.4324 |
| Testing Silhouette Score | 0.4330 |
| Training Customers | 3,470 |
| Testing Customers | 868 |

The similar training and testing Silhouette Scores indicate comparable cluster separation on unseen customers from the same historical dataset.

The clusters demonstrate moderate separation. Silhouette Score is a clustering evaluation metric, not classification accuracy.

## Customer Segments

The model identified two distinct customer segments.

The following RFM values represent the medians of each training cluster.

| Feature | Cluster 0 | Cluster 1 |
|---|---:|---:|
| Training Customers | 1,336 | 2,134 |
| Testing Customers | 338 | 530 |
| Recency | 17 days | 94 days |
| Frequency | 6 orders | 1 order |
| Monetary | 2,052.22 | 357.99 |

### Cluster 0: Active and Higher-Value Customers

These customers:

- Purchase more frequently
- Have made purchases more recently
- Have higher historical purchase values

**Potential Business Strategies:**

- Loyalty programs
- Exclusive discounts
- Personalized recommendations
- Early access to new products

### Cluster 1: Infrequent and Less Recently Active Customers

These customers:

- Purchase less frequently
- Have not purchased recently
- Have lower historical purchase values

**Potential Business Strategies:**

- Re-engagement campaigns
- Personalized discounts
- Targeted marketing campaigns
- Special promotional offers

These segment names describe observed purchasing behaviour rather than verified loyalty or churn outcomes.

## New Customer Prediction

The trained model can assign a new customer to an existing cluster based on their RFM values.

```python
new_customer = pd.DataFrame({
    'Recency': [10],
    'Frequency': [8],
    'Monetary': [1500]
})

new_log = np.log1p(new_customer)
new_scaled = scaler.transform(new_log)

new_cluster = kmeans.predict(new_scaled)

print('Predicted cluster:', new_cluster[0])
```

### Output

```text
Predicted cluster: 0
```

The customer belongs to the active and higher-value customer segment according to the trained model.

## Key Learnings

Through this project, I gained a deeper understanding of:

- Unsupervised machine learning
- Customer segmentation
- RFM analysis
- Feature engineering
- Data cleaning and preprocessing
- Skewed data distributions
- Log transformation
- Feature standardization
- Euclidean distance
- K-Means clustering
- Cluster centroids
- Inertia
- Elbow Method
- Silhouette Score
- Data leakage prevention
- Evaluating unsupervised learning models
- Predicting clusters for unseen data
- Real-world business applications of machine learning

## How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required dependencies:

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl
```

4. Upload the `Online Retail.xlsx` dataset.
5. Update the dataset path if necessary.
6. Run all notebook cells sequentially.

## Real-World Applications

Customer segmentation can help businesses with:

- Personalized marketing
- Customer retention strategies
- E-commerce analytics
- Customer behaviour analysis
- Loyalty programs
- Targeted advertising
- Product recommendations

## Limitations

- The model analyzes historical purchasing behaviour rather than predicting future spending or customer churn.
- Returns and cancellations are excluded, so monetary values represent gross positive purchases rather than net spending.
- Customer segments may change depending on the dataset and observation period.
- Evaluation on held-out customers does not establish performance on future transactions.

## 100 Days of Machine Learning 🚀

This project is part of my **100 Days, 100 Machine Learning Projects** challenge, where I build practical projects to strengthen my understanding of machine learning, explore different algorithms and understand their real-world applications.

I have kept the code beginner-friendly and well-documented, explaining not just what each step does, but also why it is necessary.

**9 projects down, 91 more to go!**

Follow along as I figure out machine learning one project at a time!

**Connect with me on X:** [@tech_vanshika](https://x.com/tech_vanshika)

⭐ If you found this project helpful, consider starring the repository!
