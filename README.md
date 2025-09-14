# 🚗 Uber Ride Analytics 2024

![Uber Ride Analytics](https://images.unsplash.com/photo-1464983953574-0892a716854b?auto=format&fit=crop&w=800&q=80)

![Dashboard GIF](https://media.giphy.com/media/3o7aD2saalBwwftBIY/giphy.gif)

## 📊 Project Overview

This project delivers a comprehensive analysis and predictive modeling workflow on the **Uber Ride Analytics Dataset 2024**, offering actionable insights into urban mobility trends, operational performance, and customer behavior.

- **Exploratory Data Analysis (EDA):** Uncover patterns in ride timings, vehicle types, revenue streams, cancellation reasons, and more.
- **Data Cleaning & Feature Engineering:** Handle missing values, parse dates, create new features (e.g., revenue per km, rush hour flags).
- **Visualization:** Interactive charts and dashboards for temporal, spatial, and categorical insights.
- **Machine Learning:** Predict ride booking outcomes using a Random Forest Classifier, with feature importance and model evaluation.
- **Business Insights:** Identify demand peaks, cancellation patterns, operational efficiency, and revenue trends.

---

## 📂 Dataset

- **Source:** [Uber Ride Analytics Dashboard (Kaggle)](https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard)
- **Records:** 148,770 rides (2024)
- **Features:** Booking details, timestamps, vehicle types, locations, payment methods, ride distances, revenue, cancellation reasons, ratings, and operational metrics.

### 📝 Data Sample

| Date       | Time     | Booking ID   | Booking Status      | Customer ID   | Vehicle Type   | Pickup Location | Drop Location   | Avg VTAT | Avg CTAT | Booking Value | Ride Distance | Driver Ratings | Customer Rating | Payment Method |
|------------|----------|--------------|---------------------|---------------|---------------|-----------------|-----------------|----------|----------|---------------|---------------|----------------|-----------------|---------------|
| 2024-03-23 | 12:29:38 | CNR5884300   | No Driver Found     | CID1982111    | eBike         | Palam Vihar     | Jhilmil         | 8.3      | 28.8     | 414.0         | 23.72         | 4.3            | 4.5             | Unknown       |
| 2024-11-29 | 18:01:39 | CNR1326809   | Incomplete          | CID4604802    | Go Sedan      | Shastri Nagar   | Gurgaon Sector 56| 4.9      | 14.0     | 237.0         | 5.73          | 4.3            | 4.5             | UPI           |
| 2024-08-23 | 08:56:10 | CNR8494506   | Completed           | CID9202816    | Auto          | Khandsa         | Malviya Nagar   | 13.4     | 25.8     | 627.0         | 13.58         | 4.9            | 4.9             | Debit Card    |
| 2024-10-21 | 17:17:25 | CNR8906825   | Completed           | CID2610914    | Premier Sedan | Central Secretariat | Inderlok    | 13.1     | 28.5     | 416.0         | 34.02         | 4.6            | 5.0             | UPI           |
| 2024-09-16 | 22:08:00 | CNR1950162   | Completed           | CID9933542    | Bike          | Ghitorni Village| Khan Market     | 5.3      | 19.6     | 737.0         | 48.21         | 4.1            | 4.3             | UPI           |

---

## 📈 Key Features & Workflow

- **Data Preparation:** Loading, inspection, datetime parsing, missing value handling, duplicate removal, string cleaning, and feature engineering.
- **EDA:** Visualize temporal patterns, vehicle type analysis, location insights, revenue & performance, payment methods, cancellation analysis, and ratings.
- **Dashboard:** Multi-metric dashboard and weekly demand heatmap for holistic insights.
- **Machine Learning:** Predict booking status with Random Forest, analyze feature importance, confusion matrix, and per-class accuracy.
- **Business Value:** Actionable insights for demand management, revenue optimization, and customer experience enhancement.

---

## 🚀 How to Run

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard).
2. Place the CSV file in the project directory or update the `DATA_PATH` in the notebook.
3. Run the notebook in Jupyter or VS Code.

---

## 📚 Project Summary

This end-to-end workflow transforms raw Uber ride data into strategic intelligence—empowering data-driven decisions for urban mobility optimization, customer experience enhancement, and operational excellence in 2024 and beyond.

---

*Made with ❤️ for data-driven urban mobility!*