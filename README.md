# 🟣 Accenture HR & Workforce Analytics Dashboard

> An interactive, executive-level Power BI dashboard designed to analyze Accenture's workforce overview, employee attrition, compensation trends, performance ratings, and recruitment pipeline.

## 📑 Table of Contents

* [About The Project](#-about-the-project)
* [Dashboard Preview](#-dashboard-preview)
* [Data Model & Tables](#-data-model--tables)
* [Folder Structure](#-folder-structure)
* [Key Insights](#-key-insights)
* [Tools & Technologies](#-tools--technologies)
* [How to Use](#-how-to-use)
* [Contact](#-contact)

## 🧊 About The Project

The **Accenture HR & Workforce Analytics Dashboard** is a high-impact Business Intelligence solution designed to give executives, HR leaders, and people analysts a **360-degree view** of organizational talent and workforce health. Built with clean, elevated visuals and a structured Star Schema data model, this dashboard transforms raw HR datasets into actionable workforce insights.

> **🎯 Primary Goal:** To monitor headcount growth, employee attrition & retention rates, compensation equity, performance & promotion trends, and training effectiveness across departments, job levels, and locations.

### 🏗️ System Architecture & Data Flow

```text
┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐     ┌───────────────────┐
│   RAW DATASETS    │     │   POWER QUERY     │     │    DATA MODEL     │     │    POWER BI UI    │
│  ───────────────  │ ──► │  ───────────────  │ ──► │  ───────────────  │ ──► │  ───────────────  │
│ • 5 Dim Tables    │     │ • Data Cleaning   │     │ • Star Schema     │     │ • KPI Cards       │
│ • 6 Fact Tables   │     │ • Type Casting    │     │ • 1:* Relations   │     │ • Drill-Throughs  │
│ • CSV Files       │     │ • Null Handling   │     │ • DAX Measures    │     │ • Page Navigation │
└───────────────────┘     └───────────────────┘     └───────────────────┘     └───────────────────┘
```

## 🎨 Dashboard Preview

The report is organized into **6 interactive pages**, saved inside the `Output/` folder for quick preview:

### 📄 Page 1: Home Page (`Home_Page.png`)
![Accenture Home Page](Output/Home_Page.png)

* **Interactive Navigation Hub:** Clean landing page with quick navigation buttons to Executive Summary, Workforce Overview, Attrition & Retention, Compensation Analytics, and Performance & Promotion pages.

### 📄 Page 2: Workforce Overview (`Workforce_Overview.png`)
![Workforce Overview](Output/Workforce_Overview.png)

* **Demographic & Organizational Breakdown:** Headcount distribution across Departments, Job Levels, and Locations.
* **Recruitment & Training Tracking:** Visibility into hiring activity and employee training participation.

### 📄 Page 3: Attrition & Retention (`Attrition_Retention.png`)
![Attrition and Retention](Output/Attrition_Retention.png)

* **Turnover Analytics:** Analyzes voluntary vs. involuntary attrition, exit reasons, and retention trends across tenure and job levels.
* **Risk Hotspots:** Identifies departments and locations experiencing higher attrition rates.

### 📄 Page 4: Compensation Analytics (`Compensation_Analytics.png`)
![Compensation Analytics](Output/Compensation_Analytics.png)

* **Salary & Pay Distribution:** Compares base pay, bonuses, and total compensation across Departments, Job Levels, and Locations.
* **Pay Equity Insights:** Highlights compensation benchmarks and variance across organizational tiers.

### 📄 Page 5: Performance & Promotion (`Performance_Promotion.png`)
![Performance and Promotion](Output/Performance_Promotion.png)

* **Performance Distribution:** Visualizes employee performance ratings across teams and roles.
* **Promotion Pipeline:** Tracks promotion counts, career progression rates, and correlation between performance and pay/retention.

### 📄 Page 6: Executive Summary (`Executive_Summary.png`)
![Executive Summary](Output/Executive_Summary.png)

* **Executive KPI Cards:** Total Headcount, Active Employees, Attrition Rate %, Average Compensation, and Promotion Rate.
* **High-Level Workforce Trends:** Tracks organizational growth, turnover velocity, and department-level summaries over time.



## 📐 Data Model & Tables

To ensure fast query performance and clean DAX calculations, the dashboard utilizes a **Star Schema** architecture built from the `Dataset/` folder:

### 🔹 Fact Tables

| Table Name | Granularity | Description |
| :--- | :--- | :--- |
| **`FactAttrition.csv`** | Per Exit Event | Captures employee attrition records, exit dates, and turnover attributes. |
| **`FactCompensation.csv`** | Per Compensation Record | Tracks base salary, bonuses, and total compensation metrics. |
| **`FactPerformance.csv`** | Per Review Cycle | Stores employee performance ratings and promotion eligibility/outcomes. |
| **`FactRecruitment.csv`** | Per Recruitment Record | Captures hiring pipeline, open roles, and candidate conversion data. |
| **`FactTraining.csv`** | Per Training Record | Tracks employee learning programs, completions, and skill development. |
| **`FactWorkforce.csv`** | Per Workforce Snapshot | Maintains core employee headcount, status, and movement metrics. |

### 🔸 Dimension Tables

| Table Name | Description |
| :--- | :--- |
| **`DimDate.csv`** | Calendar dimension (`Date`, `Month`, `Quarter`, `Year`) for time-intelligence DAX. |
| **`DimDepartment.csv`** | Department hierarchy and business unit attributes. |
| **`DimEmployee.csv`** | Employee master profile (demographics, tenure, status). |
| **`DimJobLevel.csv`** | Job levels, bands, and role hierarchy attributes. |
| **`DimLocation.csv`** | Geographic attributes (City, Region, Country/Office location). |

### 🧮 Core DAX Measures & Formulas

* **Attrition Rate (%)**

$$
\text{Attrition Rate (\%)} = \left( \frac{\text{Total Exits}}{\text{Total Headcount}} \right) \times 100
$$

```dax
Attrition Rate % = 
DIVIDE(
    COUNTROWS('FactAttrition'),
    COUNTROWS('FactWorkforce'),
    0
)
```

* **Average Compensation**

```dax
Avg Compensation = AVERAGE('FactCompensation'[TotalCompensation])
```

* **Year-over-Year (YoY) Headcount Growth**

```dax
Headcount YoY % = 
VAR CurrentYear = COUNTROWS('FactWorkforce')
VAR PreviousYear = CALCULATE(COUNTROWS('FactWorkforce'), SAMEPERIODLASTYEAR('DimDate'[Date]))
RETURN
    DIVIDE(CurrentYear - PreviousYear, PreviousYear, 0)
```

## 📁 Folder Structure

```text
📦 04 - Accenture Dashboard
 ┣ 📂 Dataset/
 ┃ ┣ 📜 DimDate.csv
 ┃ ┣ 📜 DimDepartment.csv
 ┃ ┣ 📜 DimEmployee.csv
 ┃ ┣ 📜 DimJobLevel.csv
 ┃ ┣ 📜 DimLocation.csv
 ┃ ┣ 📜 FactAttrition.csv
 ┃ ┣ 📜 FactCompensation.csv
 ┃ ┣ 📜 FactPerformance.csv
 ┃ ┣ 📜 FactRecruitment.csv
 ┃ ┣ 📜 FactTraining.csv
 ┃ ┗ 📜 FactWorkforce.csv
 ┣ 📂 Output/
 ┃ ┣ 🖼️ Attrition_Retention.png
 ┃ ┣ 🖼️ Compensation_Analytics.png
 ┃ ┣ 🖼️ Executive_Summary.png
 ┃ ┣ 🖼️ Home_Page.png
 ┃ ┣ 🖼️ Performance_Promotion.png
 ┃ ┗ 🖼️ Workforce_Overview.png
 ┗ 📜 Accenture_Dashboard.pbix
```

## 💡 Key Insights

1. **Retention Focus:** Tracking attrition by job level and department helps pinpoint where retention programs will have the highest impact.
2. **Compensation Alignment:** Comparing pay structures across departments and locations supports fair compensation benchmarking and budget planning.
3. **Talent Progression:** Linking performance ratings with promotion rates ensures high performers are recognized and retained.
4. **Workforce Planning:** Combining recruitment, training, and headcount data gives leadership a unified view for future capacity planning.

## 🛠️ Tools & Technologies

* **BI & Visualization:** Microsoft Power BI Desktop
* **Data Transformation:** Power Query (M Language)
* **Analytics & Calculations:** DAX (Data Analysis Expressions)
* **Data Modeling:** Star Schema (1-to-Many Relationships)
* **Data Sources:** CSV Datasets (6 Fact Tables & 5 Dimension Tables)

## 🚀 How to Use

Follow these steps to run the dashboard locally on your machine:

1. **Clone the Repository:**

   ```bash
   git clone https://github.com/priyal-24/Accenture-Dashboard.git
   ```

2. **Install Prerequisites:**

   * Download and install **Microsoft Power BI Desktop** (Latest Version).

3. **Open the Report File:**

   * Double-click `Accenture_Dashboard.pbix`.

4. **Configure Data Source:**

   * Go to `Transform Data` $\rightarrow$ `Data Source Settings` $\rightarrow$ `Change Source` and point to your local `/Dataset` folder.

5. **Refresh Data:**

   * Click **Refresh** on the Home ribbon to load all latest visuals and KPIs.

## 📬 Contact

* **Author:** [PRIYAL PATEL]
* **GitHub:** [@priyal-24](https://github.com/priyal-24/Accenture-Dashboard)

### ⭐ Found this project helpful? Give it a star on GitHub!

*Crafted with ❤️ for Data Analytics & Business Intelligence.*
