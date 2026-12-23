# 🏥 Hospital Operations, Financial Performance & Patient Experience Analytics

**End-to-End Healthcare Data Analytics Project | Excel | Python | Power BI**

**Developed by Rinku Joshi**

---

## 📌 Project Overview

This end-to-end healthcare analytics project focuses on hospital operations, patient demographics, visit patterns, department performance, waiting times, billing, insurance contributions, and patient satisfaction.

The project transforms healthcare datasets into meaningful analytical insights through data cleaning, validation, exploratory data analysis, financial analysis, and interactive Power BI dashboards.

The primary objective is to support data-driven hospital management decisions and identify opportunities to improve operational efficiency, financial performance, and patient experience.

## 🎯 Project Objectives

- Analyze registered and visiting patient populations.
- Identify new and repeat patient visit patterns.
- Evaluate department-wise hospital demand.
- Identify frequently recorded diagnoses.
- Analyze patient waiting times and satisfaction.
- Evaluate hospital billing and payment collection.
- Analyze insurance and patient payment contributions.
- Identify data quality and business logic issues.
- Develop interactive Power BI dashboards.
- Provide evidence-based business recommendations.

## 📂 Dataset Overview

| Dataset | Records | Columns |
|---|---:|---:|
| Patients | 5,000 | 12 |
| Visits | 12,000 | 11 |
| Billing | 12,000 | 12 |
| **Total** | **29,000** | **35** |

**Analysis Period:** January 2024 – December 2025 (visit dates).

### Dataset Relationships

- Patients to Visits: One-to-Many relationship using `patient_id`.
- Visits to Billing: One-to-One relationship using `visit_id` in the current dataset.
- A patient can visit the hospital multiple times.
- Each visit has one associated billing record in this dataset.

The number of hospital visits represents encounters rather than unique individuals.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data Cleaning and Validation |
| Python | Data Analysis |
| Pandas | Data Manipulation |
| NumPy | Numerical Analysis |
| Matplotlib | Data Visualization |
| Jupyter Notebook | Exploratory Data Analysis |
| Power BI | Business Intelligence Dashboard |
| DAX | KPI Calculations |
| PowerPoint | Project Presentation |
| GitHub | Project Documentation |

## 🔄 Project Workflow

Data Collection  
↓  
Data Cleaning  
↓  
Data Validation  
↓  
Data Relationship Analysis  
↓  
Exploratory Data Analysis  
↓  
Statistical Analysis  
↓  
Data Visualization  
↓  
Power BI Dashboard  
↓  
Business Insights and Recommendations  
↓  
Project Documentation

## 📊 Verified Key Performance Indicators

### Patient and Visit Analytics

| KPI | Result |
|---|---:|
| Registered Patients | 5,000 |
| Unique Visited Patients | 3,803 |
| Patients Without Recorded Visits | 1,197 |
| Total Hospital Visits | 12,000 |
| Repeat Patients | 3,186 |
| Repeat Patient Rate | 83.78% |
| Average Visits per Visited Patient | 3.16 |
| Average Waiting Time | 32.55 Minutes |
| Average Satisfaction Score | 3.00/5 |
| Most Common Diagnosis | Thyroid |
| Thyroid Diagnosis Records | 1,618 |
| Most Visited Department | Emergency |
| Emergency Department Visits | 2,071 |

### Financial Analytics

| KPI | Result |
|---|---:|
| Total Billing Records | 12,000 |
| Total Billing Amount | 152,524,994.00 |
| Total Amount Collected | 123,948,397.62 |
| Outstanding Balance | 28,576,596.38 |
| Collection Rate | 81.26% |
| Outstanding Balance Rate | 18.74% |
| Insurance Contribution | 24,669,473.08 |
| Patient Payment Contribution | 99,278,924.54 |
| Average Bill per Visit | 12,710.42 |

*Financial amounts are presented in the original dataset units.*

## 🏥 Department Performance

| Department | Total Visits |
|---|---:|
| Emergency | 2,071 |
| Neurology | 2,066 |
| Endocrinology | 1,984 |
| Cardiology | 1,974 |
| Orthopedics | 1,964 |
| General Medicine | 1,941 |
| **Total** | **12,000** |

Emergency recorded the highest number of visits. However, department capacity and staffing data are required before determining whether a department is overloaded.

## 📈 Key Analysis Areas

### 1. Patient Analytics

- Patient demographics
- Age group distribution
- Gender distribution
- City-wise patient analysis
- Insurance coverage
- Chronic conditions
- Repeat patient analysis
- Patient visit frequency

### 2. Hospital Operations Analytics

- Department-wise visit distribution
- Monthly hospital visit trends
- Common diagnoses
- Waiting-time analysis
- Visit-type analysis
- Length-of-stay analysis
- Peak visiting hours

### 3. Financial Analytics

- Total hospital billing
- Payment collection rate
- Outstanding balances
- Payment status distribution
- Insurance contributions
- Patient payment contributions
- Department-wise billing
- Average billing per visit

### 4. Patient Experience Analytics

- Patient satisfaction distribution
- Average satisfaction scores
- Department-wise patient experience
- Waiting time and satisfaction analysis

## 🔍 Key Business Insights

- A total of 3,803 unique patients generated 12,000 hospital visits.
- Approximately 83.78% of visited patients had more than one recorded visit.
- Emergency recorded the highest visit volume with 2,071 visits.
- Thyroid was the most frequently recorded diagnosis, with 1,618 visit records.
- The hospital collected approximately 81.26% of its recorded billing amount.
- Approximately 18.74% of the total billing amount remained outstanding.
- Average patient waiting time was 32.55 minutes.
- Average patient satisfaction was approximately 3.00 out of 5.
- The correlation between waiting time and satisfaction was approximately 0.0055, indicating no meaningful linear relationship in the current dataset.

## 🛡️ Data Quality & Validation

The project includes the following validation checks:

- Missing value detection
- Duplicate record detection
- Primary key uniqueness
- Foreign key validation
- Patient and visit ID consistency
- Billing calculation validation
- Date consistency checks
- Payment status validation

### Identified Data Quality Issues

A total of 3,036 visit records have visit dates earlier than the associated patient registration dates.

These records require source validation before the dataset can be considered fully reliable for registration-based analysis.

The issue has been documented rather than silently modifying the original dates.

## 🖥️ Power BI Dashboard

The interactive Power BI dashboard supports analysis across the following business areas:

- Executive Overview
- Department Performance
- Patient Analytics
- Financial Analytics
- Hospital Operational Efficiency

### Dashboard Features

- Interactive KPI cards
- Department-wise analysis
- Patient demographics
- Financial performance metrics
- Visit trend analysis
- Interactive filters and slicers
- Patient satisfaction analysis
- Payment status visualization

## 📊 Data Visualization

- Bar Charts
- Column Charts
- Clustered Column Charts
- Line Charts
- Pie Charts
- Doughnut Charts
- KPI Cards
- Interactive Slicers

## 📑 Project Presentation

The project includes a 30-slide PowerPoint presentation covering:

- Project Introduction
- Business Objectives
- Dataset Overview
- Data Cleaning and Validation
- Project Workflow
- Exploratory Data Analysis
- KPI Analysis
- Financial Analysis
- Data Visualization
- Power BI Dashboard
- Business Recommendations
- Project Limitations
- Final Conclusion

Presentation figures should be synchronized with the final cleaned datasets.

## 💡 Business Recommendations

- Investigate outstanding billing balances and improve payment follow-up.
- Monitor department-wise patient demand and staffing requirements.
- Evaluate waiting-time distributions to identify service delays.
- Investigate additional factors affecting patient satisfaction.
- Monitor repeat patient patterns for service planning.
- Improve registration-date validation and data quality controls.
- Establish consistent KPI definitions across all reporting tools.
- Collect hospital capacity and staffing data to support resource allocation decisions.

## ⚠️ Project Limitations

- The dataset contains unresolved registration-date inconsistencies.
- Hospital capacity and doctor availability information are unavailable.
- Treatment cost information is unavailable; therefore, profitability cannot be calculated accurately.
- Billing due dates are unavailable for detailed outstanding balance aging.
- Statistical association does not establish causation.
- The original dataset source and real-world representativeness have not been independently verified.

This project is intended for educational and portfolio purposes.

## 📁 Project Components

- Cleaned Patients Dataset
- Cleaned Visits Dataset
- Cleaned Billing Dataset
- Python Jupyter Notebook
- Interactive Power BI Dashboard
- 30-Slide PowerPoint Presentation
- README Documentation

## ▶️ How to Run the Project

### Python Analysis

1. Download or clone this repository.
2. Install Python and Jupyter Notebook.
3. Install the required Python libraries:

       pip install pandas numpy matplotlib scipy notebook

4. Keep the CSV files and Jupyter Notebook in the same folder.
5. Update the dataset paths if required.
6. Open the Jupyter Notebook.
7. Run all cells to reproduce the analysis.

### Power BI Dashboard

1. Install Microsoft Power BI Desktop.
2. Download the PBIX file.
3. Open the dashboard in Power BI Desktop.
4. Update the CSV data source paths.
5. Refresh the datasets.
6. Validate the displayed KPIs against the cleaned CSV files.
7. Explore the interactive dashboard.

### PowerPoint Presentation

1. Download the PPTX file.
2. Open it using Microsoft PowerPoint.
3. Review the project analysis and business recommendations.

## 🚀 Future Enhancements

- MySQL Database Integration
- Advanced SQL Business Queries
- Automated Data Quality Monitoring
- Hospital Capacity and Bed Occupancy Analysis
- Doctor Workload Analysis
- Financial Outstanding Balance Aging
- Patient Demand Forecasting
- Automated Data Refresh
- Advanced DAX and Time Intelligence
- Predictive Healthcare Analytics

## 📌 Project Status

**Core Analysis and Dashboard Developed — Data Quality Remediation and Reporting Validation Pending.**

## 👨‍💻 Author

**Rinku Joshi**

B.Tech – Computer Science & Engineering | 2026

Aspiring Data Analyst

### Technical Skills

Python | SQL | MySQL | Excel | Pandas | NumPy | Power BI | DAX | Data Visualization | Data Analytics

### Connect With Me

LinkedIn:  
https://www.linkedin.com/in/rinku-joshi-8a6a05322

GitHub:  
https://github.com/rinkujoshiwppr-bit

---

⭐ If you find this project useful, please star this repository.

**Thank You for Visiting My Project!**
