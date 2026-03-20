# Customer Churn Analysis using Python

## Project Overview
This project focuses on analyzing customer churn behavior using Python and data visualization techniques. The objective is to identify key factors influencing customer retention and provide actionable insights for business decision-making.

The dataset includes customer demographics, service usage, and subscription details. Various visualizations were created to explore patterns and trends related to churn.

## Objectives

Analyze customer churn patterns

Identify key factors affecting customer retention

Understand the impact of services and customer behavior

Provide data-driven insights for improving retention strategies

## Key KPIs / Questions

What percentage of customers are churning?

Which services contribute to higher churn?

How does churn vary across different customer segments?

Which payment methods are associated with higher churn?

Does tenure affect customer retention?

## Tools & Technologies Used

Python 

Pandas (Data Analysis)

NumPy

Matplotlib & Seaborn (Data Visualization)

Google Colab

## Process / Methodology
### Data Collection

Imported dataset containing customer details and service information

### Data Cleaning

Handled missing values

Corrected data types

Removed inconsistencies

### Data Exploration (EDA)

Analyzed categorical and numerical variables

Used countplots and bar charts to understand distributions

### Data Visualization

Created multiple visualizations such as:

Countplots (Churn vs Features)

Subplots for multiple categorical variables

Payment method analysis

Service usage comparison charts

## Key Insights from Customer Churn Analysis
### 1. Internet Service Type Drives Churn

Customers using Fiber Optic Internet show the highest churn rate compared to DSL and those without internet service. This indicates that although fiber offers high speed, it may be associated with higher cost or dissatisfaction, leading to increased customer attrition.

### 2. Lack of Value-Added Services Increases Churn

Customers who do not have services such as:

Online Security

Tech Support

Device Protection

are significantly more likely to churn. This suggests that additional support and security features play a crucial role in customer retention.

### 3. Tech Support Has Strong Impact on Retention

Among all services, Tech Support shows a clear pattern:

Customers without tech support have very high churn

Customers with tech support are more likely to stay

This highlights the importance of after-sales service and customer assistance.

### 4. Streaming Services Have Moderate Impact

Services like:

Streaming TV

Streaming Movies

show less variation in churn rates. This suggests that entertainment services alone are not strong drivers of customer retention.

### 5. Phone Services Have Low Influence

Features like:

Phone Service

Multiple Lines

do not show a strong impact on churn. This indicates that core telecom services are less influential compared to internet-based services.

### 6. Customers Without Internet Service Rarely Churn

Customers with “No Internet Service” category show very low churn. This may indicate:

Lower expectations

Simpler service usage

More stable customer base

### 7. Payment Method Influences Churn Behavior

Certain payment methods (especially electronic check) tend to have higher churn rates. This suggests:

Possible issues with billing experience

Less committed or flexible customers

### 8. Service Bundling Improves Retention

Customers who subscribe to multiple services together are less likely to churn. This shows that:
👉 Bundled services increase customer stickiness and loyalty

## Conclusion

This analysis highlights the importance of value-added services and customer engagement in reducing churn. Businesses can improve retention by focusing on:

Offering bundled services

Enhancing customer support

Targeting high-risk customers with personalized strategies

The project demonstrates how data analysis and visualization can transform raw data into meaningful insights for better decision-making.
