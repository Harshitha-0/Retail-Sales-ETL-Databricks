# 📊 Retail Sales ETL Pipeline & Dashboard

## 📌 Overview

This project demonstrates an end-to-end data pipeline built using Databricks and a Power BI dashboard to analyze retail sales data.

## 🛠 Tools & Technologies

* Databricks (PySpark, SQL)
* Power BI
* Delta Lake

## ⚙️ Project Workflow

* Loaded raw retail sales data into Databricks
* Performed data cleaning (handled missing values and duplicates)
* Resolved inconsistent timestamp formats using `try_to_timestamp`
* Created new features (Month, Year) for analysis
* Performed SQL analysis (country-wise sales, monthly trends, top products)
* Built an interactive Power BI dashboard
* Stored processed data in Delta format

## 📊 Dashboard Insights

* Total Sales, Orders, and Customers overview
* Monthly sales trend analysis
* Sales distribution by country
* Top-selling products
* Country-wise contribution to total sales

## 📸 Dashboard Preview

(Add your dashboard screenshot here)

## 📁 Project Structure

* `data/` → Dataset (CSV)
* `notebook/` → Databricks notebook
* `dashboard/` → Power BI dashboard file
* `images/` → Dashboard screenshots

## 🚀 Key Highlights

* Built a complete ETL pipeline using PySpark
* Handled real-world messy data (multiple date formats)
* Integrated SQL and Python workflows
* Created interactive dashboard for business insights

## 🔗 Dataset

Online Retail Dataset

