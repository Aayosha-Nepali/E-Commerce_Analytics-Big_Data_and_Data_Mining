# E-Commerce Analytics: Big Data and Data Mining

A data warehousing and data mining project on a large e-commerce dataset, covering customer, order, product, supplier, and review data. The project was completed as group coursework for CT6008NI Big Data and Data Mining at Islington College (London Metropolitan University) by a team of five.

This repository contains the analytics and data mining workstream, which I was responsible for. The Power BI dashboards and the SQL Server work (SSMS, SSIS, SSAS) were built by other members of the team.

## Overview

The goal of the project was to turn raw transactional data into insights a business could act on: who the customers are, which of them are likely to buy again, and which product categories are bought together. The work moves from data modelling and cleaning through to machine learning models and business recommendations.

## Data Modelling

- Designed an E-Commerce Sales star schema with a defined grain statement
- Built fact and dimension tables, including conformed dimensions shared across subject areas and a dedicated time dimension

## Data Preparation and Exploratory Analysis

All preparation was carried out in PySpark:

- Handled missing values and invalid entries
- Recalculated line totals to correct inconsistencies in the source data
- Resolved duplicate records
- Checked referential integrity across tables
- Built the FactSales table with a discounted total for revenue analysis

## Data Mining

### Customer Segmentation
KMeans clustering on 10 engineered customer features. After comparing values of k, three segments were selected, with a silhouette score of approximately 0.47.

### Repeat-Purchase Prediction
A Logistic Regression model predicting whether a customer will make another purchase. Class imbalance in the target was addressed before training, and the model was evaluated using AUC-ROC, accuracy, precision, recall, and F1 score.

### Market Basket Analysis
FP-Growth was used to find products that are frequently bought together, producing six category-level association rules.

### Review Analysis
Analysis of customer reviews to understand satisfaction patterns and how they relate to products and purchasing behaviour.

## Outputs

- Eight visualisations supporting the analysis
- Interpretation of every analysis in business terms
- Strategic recommendations for each of the four dashboard pages

## Tech Stack

| Area | Technologies |
|------|--------------|
| Processing and Analysis | PySpark, Spark MLlib |
| Machine Learning | KMeans, Logistic Regression, FP-Growth |
| Data Modelling | Star schema design |
| Team Tooling | SQL Server (SSMS, SSIS, SSAS), Power BI |

## Team

This was a five-person group project. My contribution covered the schema design, data preparation, data mining, review analysis, visualisations, and the written analysis and recommendations.
