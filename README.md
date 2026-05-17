# Customer Segmentation Using K-Means Clustering

## Project Overview
This project uses the K-Means Clustering algorithm to group customers of a retail store based on their purchasing behavior.

Customers are segmented using:
- Annual Income
- Spending Score

The goal is to identify different customer groups for better business decision-making and targeted marketing.

---

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Algorithm
### K-Means Clustering
K-Means is an unsupervised machine learning algorithm used to divide data into clusters based on similarities.

---

## Dataset
Dataset used:
Mall Customers Dataset from Kaggle.

Features used:
- Annual Income (k$)
- Spending Score (1-100)

---

## Project Workflow
1. Import libraries
2. Load dataset
3. Select important features
4. Use Elbow Method to find optimal clusters
5. Train K-Means model
6. Visualize customer segments

---

## Output
The project generates:
- Elbow Method graph
- Customer segmentation scatter plot
- Cluster centers

Customers are grouped into different categories such as:
- High income & high spending
- High income & low spending
- Low income & high spending
- Average customers

---

## How to Run the Project

1. Install required libraries

```bash
pip install pandas matplotlib seaborn scikit-learn
