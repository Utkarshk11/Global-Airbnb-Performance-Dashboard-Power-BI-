# 🌍 Global Airbnb Performance Dashboard | Power BI

**An Interactive Business Intelligence Dashboard for Analyzing Airbnb's Global Performance Across 10 Major Cities**

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-green?style=for-the-badge)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-orange?style=for-the-badge)

---

## 📌 Project Overview

The **Global Airbnb Performance Dashboard** is an interactive three-page Power BI project designed to analyze Airbnb's global marketplace performance across 10 major cities.

The dashboard explores listing growth, market concentration, property types, customer ratings, review frequency, seasonal booking patterns, and host verification signals.

Using Power BI, Power Query, DAX, and data modeling, raw Airbnb data is transformed into meaningful business insights that help understand marketplace growth, customer satisfaction, market distribution, and platform trust.

The project analyzes:

- **279K+** Airbnb listings
- **182K+** hosts
- **5.37 Million** customer reviews
- **10** major cities
- **144** property types

---

## 📊 Dashboard Preview

### 🏠 Page 1: Global Performance & Listing Growth

![Global Airbnb Performance Dashboard - Overview](Images/Airbnb_Overview.png)

<img width="1575" height="1200" alt="Airbnb_page-0001" src="https://github.com/user-attachments/assets/7e8be598-21ae-4669-8b43-92c0cda35b81" />

This page provides a high-level overview of Airbnb's marketplace performance and analyzes the evolution of new listings between 2008 and 2020.

**Key Metrics:**
- Total Listings: 279,712
- Total Cities: 10
- Total Hosts: 182,024
- Property Types: 144
- Total Reviews: 5.373 Million

**Key Analysis:**
- Analyzed listing growth from 2008 to 2020.
- Compared Entire Place, Hotel Room, Private Room, and Shared Room listings.
- Identified six marketplace lifecycle stages:
  - Introduction
  - Growth
  - Maturity
  - Decline
  - Reinvention
  - COVID-19
- Identified 2015 as the peak year for new listings.
- Examined the impact of regulatory restrictions during 2016–2017.
- Analyzed the recovery in 2018–2019 and the decline during COVID-19 in 2020.

**Business Insight:**

Airbnb experienced significant listing growth until 2015. Growth slowed during 2016–2017, followed by a recovery in 2018–2019. The COVID-19 pandemic disrupted this growth trajectory in 2020.

---

### 🌆 Page 2: Market Share & Customer Ratings

![Global Airbnb Performance Dashboard - Market Share](Images/Airbnb_Market_Share.png)

<img width="1575" height="1200" alt="Airbnb_page-0002" src="https://github.com/user-attachments/assets/cae87bad-e764-411a-8709-fc9f4c41086e" />

This page analyzes Airbnb's geographical market distribution and customer satisfaction across 10 major cities.

**Key Analysis:**

**1. Market Share by City**
- Compared listing distribution across 10 cities.
- Analyzed Superhost and Non-Superhost listings.
- Developed cumulative market share analysis.
- Identified the contribution of major cities to total listings and reviews.

**2. Average Property Prices**

Compared average prices across four accommodation categories:

| Property Type | Average Price |
|---|---:|
| Hotel Room | $800 |
| Entire Place | $673 |
| Shared Room | $580 |
| Private Room | $462 |

**3. Customer Ratings**

Analyzed five customer satisfaction dimensions:

- Accuracy
- Cleanliness
- Communication
- Location
- Value

Compared ratings across Bangkok, Istanbul, Hong Kong, Rome, New York, Paris, Sydney, Cape Town, Rio de Janeiro, and Mexico City.

**Business Insights:**
- Paris, New York, and Sydney account for approximately 48.4% of total listings and 59% of total reviews.
- Paris leads in listing and review volume.
- Mexico City and Rio de Janeiro are among the highest-rated cities.
- Hong Kong and Istanbul have comparatively lower overall ratings.
- Cleanliness and Value are generally the lowest-scoring rating dimensions.

---

### ⭐ Page 3: Review Frequency, Seasonality & Host Trust

![Global Airbnb Performance Dashboard - Reviews and Trust](Images/Airbnb_Reviews_Trust.png)

<img width="1575" height="1200" alt="Airbnb_page-0003" src="https://github.com/user-attachments/assets/21a64737-74ec-4703-899b-188c7d1c3082" />

This page explores customer review behaviour, seasonal review patterns, and host identity verification.

**1. Review Frequency**
- Analyzed the number of reviews submitted by customers.
- Examined customer review frequency.
- Developed cumulative percentage analysis.
- Identified that most customers submitted only one review.
- Found that 98.8% of customers submitted three reviews or fewer.

**2. Seasonal Review Analysis**
- Analyzed monthly review patterns across five cities.
- Compared Mexico City, New York, Paris, Rome, and Sydney.
- Identified seasonal travel trends.

**Key Findings:**
- Paris and Rome experience higher review activity between April and August.
- New York experiences increased review activity during November and December.
- Seasonal patterns highlight differences in travel behaviour across geographical markets.

**3. Host Trust & Verification**

Analyzed host identity verification and profile picture availability.

| Host Verification | Profile Picture | Percentage |
|---|---|---:|
| Not Verified | No Profile Picture | 0.3% |
| Not Verified | Profile Picture | 32.6% |
| Verified | No Profile Picture | 0.1% |
| Verified | Profile Picture | 66.9% |

**Business Insight:**

Approximately two-thirds of Airbnb hosts are identity-verified and have a profile picture, indicating the importance of trust signals in the platform's marketplace.

---

## 💡 Key Business Insights

The dashboard provides the following important findings:

1. **Marketplace Growth:** New listings reached their highest point in 2015 before experiencing slower growth and a major disruption in 2020.

2. **Market Concentration:** Paris, New York, and Sydney represent approximately 48.4% of total listings and 59% of total reviews.

3. **Pricing Analysis:** Hotel rooms have the highest average price ($800), while private rooms have the lowest ($462).

4. **Customer Satisfaction:** Mexico City and Rio de Janeiro demonstrate strong overall customer ratings.

5. **Customer Engagement:** Approximately 98.8% of customers submitted three reviews or fewer.

6. **Seasonality:** Paris and Rome experience stronger review activity during European summer, while New York sees increased activity during the holiday season.

7. **Host Trust:** Approximately 66.9% of hosts are both identity-verified and have a profile picture.

---

## 🛠️ Tools & Technologies

| Technology | Application |
|---|---|
| Power BI | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | Measures, KPIs, and calculations |
| Data Modeling | Establishing relationships between datasets |
| Data Visualization | Charts, graphs, heatmaps, and KPI cards |
| Data Analysis | Identifying trends and business insights |
| Data Storytelling | Communicating analytical findings |

---

## ⚙️ Project Workflow

The project followed an end-to-end data analytics workflow:

**1. Data Collection**
- Worked with Airbnb listing, host, and review datasets.
- Prepared the data for analysis.

**2. Data Cleaning & Transformation**
- Used Power Query to clean and transform raw datasets.
- Validated data and prepared fields for analysis.

**3. Data Modeling**
- Established relationships between listings and reviews.
- Structured the data model to support cross-dataset analysis.

**4. DAX Development**
- Created calculated measures for KPIs and analytical metrics.
- Developed calculations for listing trends, market share, customer ratings, and review frequency.

**5. Dashboard Development**
- Designed three interactive dashboard pages.
- Used KPI cards, line charts, bar charts, cumulative percentage charts, heatmaps, and other visual elements.

**6. Business Analysis**
- Identified marketplace growth patterns.
- Evaluated city-level performance.
- Analyzed customer satisfaction and host trust signals.
- Converted analytical findings into actionable business observations.

---

## 📁 Repository Structure

```text
Global-Airbnb-Performance-Dashboard/
│
├── Images/
│   ├── Airbnb_Overview.png
│   ├── Airbnb_Market_Share.png
│   └── Airbnb_Reviews_Trust.png
│
├── Dataset/
│   └── Airbnb_Dataset
│
├── Global_Airbnb_Performance.pbix
│
└── README.md
```

*Note: Add your actual PBIX file, dataset, and screenshots to the repository. The folder structure above is a suggested organization.*

---

## 🚀 How to View the Dashboard

1. Clone or download this repository.
2. Download and install Microsoft Power BI Desktop.
3. Open `Global_Airbnb_Performance.pbix`.
4. Explore all three dashboard pages.
5. Interact with the available visuals and filters.

**Note:** The Power BI Desktop file is required to explore the interactive dashboard. The screenshots provide static previews.

---

## 🎯 Skills Demonstrated

- Data Cleaning & Transformation
- Power Query
- DAX Measures
- Data Modeling
- KPI Development
- Business Intelligence
- Market Share Analysis
- Customer Satisfaction Analysis
- Trend & Seasonality Analysis
- Data Visualization
- Analytical Storytelling

---

## 👨‍💻 Author

**Utkarsh Khobragade**

Aspiring Data Analyst | Power BI | SQL | Python | Advanced Excel | Microsoft Fabric

Interested in transforming raw data into meaningful insights and building interactive business intelligence solutions.

---

⭐ If you find this project useful, consider giving this repository a star!

#PowerBI #DataAnalytics #BusinessIntelligence #DataVisualization #Airbnb #DataAnalysis
