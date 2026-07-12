Lab 1: Data Visualization, Data Preprocessing, and Statistical Analysis Using Python in Jupyter Notebook

Purpose of the Lab

The purpose of this lab was to apply data visualization, data preprocessing, and statistical analysis techniques using Python in Jupyter Notebook using the Tourism & Hospitality Industry Analysis dataset. The dataset was explored to understand tourism trends, tourist spending behavior, hotel performance, customer satisfaction, and tourism revenue across different countries and cities. Various visualization, preprocessing, and statistical techniques were implemented to improve data quality and generate meaningful insights that can support future predictive analytics and data mining tasks.

Key Insights from Visualizations and Statistical Measures

The visualizations revealed a positive relationship between Tourist Spending and Tourism Revenue, indicating that higher tourist expenditure generally contributes to increased tourism income. The distribution plots showed that most tourists spend within a moderate spending range, while tourism revenue exhibited a relatively balanced distribution with no significant outliers. The bar chart highlighted the varying proportions of different travel purposes, demonstrating that certain purposes attract a larger share of visitors. Statistical analysis showed moderate variability across tourism-related variables, while the correlation matrix identified strong positive relationships between Tourism Revenue, Tourist Spending, and Eco Tourism Revenue, suggesting that these variables are valuable predictors for future regression and machine learning models.

Challenges and Decisions

The original dataset contained no missing values; however, missing value handling techniques were still implemented using median imputation for numerical variables and mode imputation for categorical variables to demonstrate appropriate preprocessing practices. The Interquartile Range (IQR) method was selected for outlier detection because it is a robust statistical technique that does not assume any specific data distribution. Since no significant outliers were detected, the dataset remained unchanged after outlier analysis. Random sampling and feature elimination were performed to demonstrate data reduction techniques and reduce computational complexity. Finally, Min-Max Scaling was applied to normalize selected numerical variables, while Tourist Satisfaction Score was discretized into Low, Medium, and High categories to prepare the dataset for future classification, clustering, and association rule mining tasks.
