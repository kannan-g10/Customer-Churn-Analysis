# 📞 Telecom Customer Churn Analysis Dashboard

## 🚀 Project Overview
This project is an end-to-end business intelligence solution designed to analyze, understand, and reduce customer attrition for a telecommunications provider. By converting raw customer transactional and demographic records into interactive, visual data products, this dashboard empowers retention teams to isolate high-risk customer segments, evaluate service-related pain points, and design data-driven customer loyalty strategies.

## ❓ Problem Statement
Customer retention is one of the primary drivers of long-term profitability in the telecom sector. The key operational challenges solved by this analytical dashboard include:
* **📉 High Churn Outliers:** Identifying why **26.5% of the customer base** is churning and where the revenue leakages are concentrated.
* **📦 Contractual Vulnerabilities:** Isolating risk segments across contract types, specifically addressing why **Month-to-month contract holders exhibit a staggering 42.7% churn rate**.
* **🔌 Service Quality Disconnects:** Uncovering why high-tier services like **Fiber Optic connections suffer from an alarming 41.9% attrition rate** compared to traditional DSL lines.
* **⏳ Tenure Risk Windows:** Tracking critical customer lifecycles, recognizing that churned customers leave at an average of **18 months** compared to the retained average of **37.6 months**.

## 💾 Dataset Information
The analysis utilizes the structured **Telco Customer Churn dataset**, containing 7,043 unique customer profiles with 21 operational attributes:
* **👤 Demographics:** Customer ID, Gender, Senior Citizen status, Partner, and Dependents.
* **🛡️ Services Subscribed:** Phone Service, Multiple Lines, Internet Service (DSL, Fiber Optic, None), Online Security, Online Backup, Device Protection, Tech Support, Streaming TV, and Streaming Movies.
* **💳 Account & Billing:** Contract Type (Month-to-month, One year, Two year), Paperless Billing, Payment Method (Electronic check, Mailed check, Bank transfer, Credit card).
* **💰 Financial Metrics & Status:** Monthly Charges, Total Charges, and the Target Variable (**Churn: Yes/No**).

## 🛠️ Tools & Technologies Used
* **📊 BI Tool:** Power BI Desktop
* **🧹 Data Prep & ETL:** Power Query (M Language) for handling empty spaces, structuring financial metrics, and column formatting (e.g., converting text-based `TotalCharges` to clean numeric states).
* **🏗️ Data Modeling:** Star Schema framework utilizing clean Fact-Dimension relationships to link customer demographics with operational metrics.
* **🧮 Analytics Engine:** Advanced DAX (Data Analysis Expressions) for calculated measures (Churn Rate %, Total Churn, At-Risk Revenue, and Lifespan Value).

## 🖥️ Dashboard Preview
* ** Home Page:**

  <img width="2614" height="1526" alt="image" src="https://github.com/user-attachments/assets/d6c24158-f6c5-4103-88e5-fd9aa98ed0c7" />

---
* ** Summary Page:**

  <img width="2644" height="1538" alt="image" src="https://github.com/user-attachments/assets/55257aa2-0fc7-4fc7-b996-fa7cbbd68091" />

---
* ** Q&A Page:**
  <img width="2540" height="1182" alt="image" src="https://github.com/user-attachments/assets/0d07c5b9-7ca7-41bc-a93c-607bf9c8ed1b" />

---

* **📦 Service & Product Breakdown:**
  *(Insert your second dashboard image link here)*
  *Highlights the correlation between technical support absence, internet service types (Fiber Optic spikes), and customer churn.*

---

* **🗺️ Customer Demographics & Payment Insights:**
  *(Insert your third dashboard image link here)*
  *Displays behavioral trends highlighting that customers paying via Electronic Check represent the highest velocity of churn.*

## 🔮 Future Enhancements
* **🤖 Predictive Churn Modeling:** Integrate a machine learning classification model (e.g., Logistic Regression or XGBoost) via Python inside Power BI to score the churn probability of active customers in real-time.
* **🎯 Proactive Campaign Testing:** Implement an A/B testing tracker to measure the retention success rate of target promotions offered to Month-to-month customers before their 18-month tenure drop-off window.
* **🔄 Automated Live Refresh:** Connect the Power BI dataset to a cloud data warehouse (e.g., Snowflake or AWS Redshift) with scheduled automated data refreshes.

## 🏁 Conclusion
This dashboard bridges the gap between raw subscriber tables and executive retention strategy. By converting fragmented rows of customer interactions into clean behavioral bins and interactive service indicators, it provides the business with a scalable template to proactively protect monthly recurring revenue (MRR) and optimize customer lifetime value (CLV).
