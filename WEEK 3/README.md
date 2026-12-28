# Week 3 – Customer Segmentation Using K-Means Clustering

## Introduction

Customer Segmentation is the process of dividing customers into groups based on similar characteristics and behaviours.

This project uses the K-Means Clustering algorithm, an Unsupervised Machine Learning technique, to discover customer patterns using annual income and spending score.

## Aim

To analyze mall customer data and create meaningful customer groups using K-Means Clustering.

## Dataset Description

- **Dataset Name:** Mall Customer Segmentation Data
- **Dataset File:** Mall_Customers.csv
- **Dataset Source:** Kaggle
- **Input Features:**
  - Annual Income (k$)
  - Spending Score (1-100)

**Dataset Link:** https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

## Software Requirements

- Python 3
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Methodology

### 1. Data Collection
Download and load the Mall Customers dataset using Pandas.

### 2. Data Exploration
Understand the dataset by checking its shape, columns, data types, missing values and duplicate records.

### 3. Data Visualization
Use histograms, box plots and scatter plots to understand customer income and spending patterns.

### 4. Feature Selection
Choose Annual Income and Spending Score for customer grouping.

### 5. Feature Scaling
Apply StandardScaler to bring the selected features to a comparable scale.

### 6. Optimal Cluster Selection
Use the Elbow Method to identify a suitable number of clusters.

### 7. Model Building
Train the K-Means Clustering algorithm and assign customers to different groups.

### 8. Model Evaluation
Calculate the Silhouette Score to evaluate the quality of clustering.

### 9. Cluster Visualization
Display customer groups and cluster centroids using a scatter plot.

## Key Outcomes

- Understanding Unsupervised Machine Learning.
- Identifying customer spending patterns.
- Grouping customers based on income and spending behaviour.
- Visualizing customer segments.
- Evaluating clustering performance.

## Conclusion

K-Means Clustering provides an effective way to discover customer groups without predefined labels. The analysis helps understand customer behaviour and supports businesses in developing better marketing and customer engagement strategies.
