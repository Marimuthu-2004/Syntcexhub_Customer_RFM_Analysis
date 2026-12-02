# CUSTOMER SEGMENTATION USING RFM ANALYSIS

## Internship Project Report
**Organization:** Syntecxhub  
**Internship Domain:** Data Analysis  
**Project:** Project 1 – Customer Segmentation using RFM Analysis  
**Project Title:** Customer Segmentation Using Recency, Frequency and Monetary Analysis

**Submitted By:** Your Name  
**Course / Department:** Your Department  
**Submission Date:** Your Date

---

## 1. INTRODUCTION

Customer segmentation is an important technique in data analytics that helps businesses understand customer purchasing behavior and divide customers into meaningful groups.

This project focuses on Customer Segmentation using RFM Analysis. RFM stands for Recency, Frequency, and Monetary Value. It is a method used to identify valuable customers based on their transaction history.

By analyzing customer purchasing patterns, businesses can identify loyal customers, new customers, potential customers, and customers who may be at risk of leaving.

The main purpose of this project is to analyze transactional customer data, calculate RFM metrics, create customer segments, and provide targeted marketing recommendations.

## 2. PROJECT OBJECTIVES

The objectives of this project are:

1. Clean and prepare transactional customer data.
2. Calculate Recency, Frequency, and Monetary metrics.
3. Assign RFM scores to customers.
4. Segment customers into groups such as loyal, churn risk, and new customers.
5. Analyze the purchasing behavior of each customer segment.
6. Provide targeted marketing recommendations.
7. Visualize customer segments using charts and graphs.

## 3. PROJECT REQUIREMENTS

The project follows the requirements provided in the Syntecxhub internship instructions.

### Requirement 1: Clean and Prepare Transactional Customer Data

- Load the customer transaction dataset.
- Understand the dataset structure.
- Check missing values.
- Identify and remove duplicate records.
- Handle invalid and cancelled transactions where applicable.
- Prepare the data for customer-level analysis.

### Requirement 2: Calculate RFM Metrics

Calculate the three important customer metrics:

**Recency:** Number of days since the customer's last purchase.

**Frequency:** Number of transactions made by the customer.

**Monetary:** Total amount spent by the customer.

### Requirement 3: Segment Customers into Groups

Use RFM scores to classify customers into meaningful groups, such as:

- Champions
- Loyal Customers
- Potential Loyalists
- New Customers
- At Risk Customers
- Hibernating Customers

### Requirement 4: Analyze Customer Behavior

Analyze each segment based on:

- Number of customers.
- Purchasing frequency.
- Recent purchasing activity.
- Total customer spending.
- Revenue contribution.

### Requirement 5: Provide Targeted Marketing Recommendations

Develop marketing strategies based on customer behavior.

### Requirement 6: Visualize Customer Segments

Create charts and graphs to present customer distribution, RFM metrics, and segment performance.

## 4. DATASET DESCRIPTION

The project uses transactional customer data containing information about customer purchases.

The dataset may contain the following fields:

| Column | Description |
|---|---|
| Invoice | Invoice or transaction number |
| StockCode | Product identification code |
| Description | Product description |
| Quantity | Purchased quantity |
| InvoiceDate | Transaction date |
| Price | Product price |
| Customer ID | Customer identification |
| Country | Customer country |

The dataset is used to calculate customer-level purchasing metrics.

## 5. TOOLS AND TECHNOLOGIES

The following tools and technologies are used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

## 6. DATA CLEANING AND PREPROCESSING

Data preprocessing is performed to improve the quality of the dataset.

The main steps include:

1. Importing the required Python libraries.
2. Loading the transaction dataset.
3. Checking dataset dimensions and data types.
4. Identifying missing values.
5. Removing duplicate records.
6. Handling invalid transaction records.
7. Preparing transaction data for RFM calculations.

This process ensures that the customer analysis is based on appropriately prepared data.

## 7. RFM METRIC CALCULATION

### 7.1 Recency

Recency measures how recently a customer purchased a product.

Formula:

Recency = Reference Date − Last Purchase Date

A lower Recency value indicates that the customer purchased more recently.

### 7.2 Frequency

Frequency measures how often a customer makes purchases.

Formula:

Frequency = Number of Unique Transactions

A higher Frequency value indicates more frequent purchases.

### 7.3 Monetary

Monetary measures the total amount spent by a customer.

Formula:

Monetary = Sum of Transaction Revenue

A higher Monetary value indicates greater customer spending.

## 8. RFM SCORING

After calculating the RFM metrics, scores are assigned to each customer.

Customers are evaluated based on their Recency, Frequency, and Monetary values.

The scores are combined to create an overall RFM score.

This score helps identify customer value and purchasing behavior.

## 9. CUSTOMER SEGMENTATION

Based on the RFM scores, customers are divided into different groups.

### Champions
Customers who purchase recently, frequently, and generate high revenue.

### Loyal Customers
Customers who regularly purchase products and contribute consistently to business revenue.

### Potential Loyalists
Customers who show promising purchasing behavior and may become loyal customers.

### New Customers
Customers who have recently started purchasing.

### At Risk Customers
Customers who have not purchased recently and may stop purchasing.

### Hibernating Customers
Customers with low recent purchasing activity who may need re-engagement.

## 10. CUSTOMER BEHAVIOR ANALYSIS

Customer behavior is analyzed by comparing the different RFM segments.

The analysis focuses on:

- Customer count by segment.
- Average Recency by segment.
- Average Frequency by segment.
- Average Monetary value by segment.
- Revenue contribution by segment.

This analysis helps businesses understand which customer groups generate the most value and which groups need additional attention.

## 11. DATA VISUALIZATION

The following visualizations can be created as part of the project:

1. Recency Distribution.
2. Frequency Distribution.
3. Monetary Distribution.
4. RFM Score Distribution.
5. Customer Segment Distribution.
6. Revenue by Customer Segment.
7. Customer Count by Segment.
8. Customer Purchasing Behavior Analysis.

These visualizations make customer behavior easier to understand and communicate.

## 12. TARGETED MARKETING RECOMMENDATIONS

### Champions
- Provide exclusive discounts and rewards.
- Introduce referral programs.
- Maintain customer relationships.

### Loyal Customers
- Offer loyalty memberships.
- Provide personalized product recommendations.
- Encourage repeat purchases.

### Potential Loyalists
- Provide special promotional offers.
- Encourage customers to purchase again.
- Introduce loyalty rewards.

### New Customers
- Provide welcome discounts.
- Share product recommendations.
- Encourage a second purchase.

### At Risk Customers
- Send personalized re-engagement emails.
- Offer suitable discounts.
- Encourage customers to return.

### Hibernating Customers
- Conduct win-back campaigns.
- Provide special promotional offers.
- Share relevant product updates.

## 13. EXPECTED PROJECT OUTCOME

After completing the project, the business will have:

- Cleaned and prepared transactional customer data.
- Calculated Recency, Frequency, and Monetary metrics.
- Assigned RFM scores to customers.
- Identified different customer segments.
- Analyzed customer purchasing behavior.
- Developed targeted marketing recommendations.
- Created visualizations to communicate customer insights.

## 14. BUSINESS BENEFITS

RFM analysis provides several benefits:

1. Helps identify high-value customers.
2. Improves customer retention.
3. Supports targeted marketing campaigns.
4. Helps identify customers at risk of churn.
5. Improves customer engagement.
6. Supports data-driven business decisions.

## 15. CONCLUSION

The Customer Segmentation using RFM Analysis project demonstrates how data analytics can be used to understand customer purchasing behavior.

By cleaning transactional data, calculating Recency, Frequency, and Monetary metrics, and segmenting customers, businesses can identify different customer groups based on their value and activity.

The analysis helps businesses identify loyal customers, new customers, potential customers, and customers at risk of leaving.

The project also demonstrates the importance of data visualization and targeted marketing recommendations in business decision-making.

Overall, this project provides practical experience in Python-based data analysis and customer segmentation.

## 16. FUTURE SCOPE

The project can be extended through:

- Interactive dashboards using Power BI or Tableau.
- Machine learning-based customer clustering.
- Customer churn prediction.
- Customer lifetime value analysis.
- Automated customer segmentation.
- Regular monitoring of customer purchasing behavior.

## 17. REFERENCES

- Syntecxhub Internship Program Instructions.
- Python Documentation.
- Pandas Documentation.
- NumPy Documentation.
- Matplotlib Documentation.
- Seaborn Documentation.

---

**Project:** Customer Segmentation Using RFM Analysis  
**Organization:** Syntecxhub  
**Internship Domain:** Data Analysis
