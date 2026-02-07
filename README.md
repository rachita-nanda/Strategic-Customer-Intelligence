# Strategic Customer Intelligence using K-Means Clustering

## Project Overview
Strategic Customer Intelligence is a data-driven customer segmentation project that applies K-Means clustering to identify distinct customer groups based on demographics, income, and purchasing behavior.

The project focuses on transforming raw customer data into actionable insights that support strategic marketing, personalized engagement, and informed business decisions. It demonstrates a complete machine learning workflow from data preprocessing to cluster profiling and interpretation.



## Business Objective
The primary objectives of this project are:

- To identify meaningful customer segments  
- To understand spending and purchasing patterns  
- To enable targeted and personalized marketing  
- To improve customer retention strategies  
- To support data-driven decision-making  



## Methodology

### Data Preprocessing
- Handling missing values  
- Removing inconsistencies  
- Correcting data types  

### Feature Engineering
- Deriving family size  
- Computing total spending  
- Calculating customer tenure  
- Aggregating purchase behavior metrics  

### Outlier Treatment
- Quantile-based capping  
- Handling skewed distributions  

### Exploratory Data Analysis
- Distribution analysis  
- Correlation analysis  
- Category-wise exploration  

### Feature Scaling
- Standardization using StandardScaler  

### Clustering
- K-Means clustering implementation  
- Optimal cluster selection using Elbow Method  
- Validation using Silhouette Score  

### Cluster Profiling
- Segment-level behavioral analysis  
- Business interpretation of clusters  



## Dataset Description
The dataset contains customer-level information including:

- Demographics (age, education, marital status)  
- Income levels  
- Product-wise spending  
- Purchase channel usage (web, store, catalog)  
- Engagement and recency metrics  



## Key Insights
- Customers can be grouped into clear segments based on income and spending  
- High-income customers tend to use multiple purchase channels  
- Family size influences purchasing behavior  
- Segmentation enables better targeting and marketing optimization  



## Tech Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  



## How to Run

1. Install dependencies:

pip install -r requirements.txt

2. Open and run:

notebooks/Strategic_Customer_Intelligence.ipynb


## Future Improvements
- Applying advanced clustering techniques such as DBSCAN  
- Building an interactive dashboard  
- Automating the segmentation pipeline  
- Integrating real-time customer data  



## Author
Rachita Nanda  
Aspiring Data Scientist with interests in Machine Learning and Analytics
