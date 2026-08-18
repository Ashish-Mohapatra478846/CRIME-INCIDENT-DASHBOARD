# City Crime Analytics Dashboard

## 📌 Project Overview
The **City Crime Analytics** project is an end-to-end data analysis and visualization endeavor built entirely in Microsoft Excel. It takes raw, unstructured crime data from the file `crime_incidents_messy (1).xlsx` and transforms it into a clean, interactive dashboard. 

The goal of this project is to provide actionable insights into city-wide crime trends, helping to identify high-risk districts, assess property loss, track case resolution statuses, and analyze the severity of different incidents.

---

## 🛠️ Project Workflow

1. **Data Cleaning:** 
   * Processed the raw `crime_incidents_messy (1).xlsx` dataset to handle missing values, correct formatting inconsistencies, and standardize text entries (e.g., standardizing crime types and gender formats).
2. **Data Analysis (Pivot Tables):** 
   * Created dynamic Pivot Tables to aggregate data. 
   * Calculated key metrics such as incident counts by district, sum of property loss by crime type, and case status distributions.
3. **Dashboard Creation:** 
   * Designed an interactive dashboard using Pivot Charts.
   * Implemented Slicers (District, Severity) to allow users to dynamically filter and explore the data.

---

## 📊 Key Features & Insights
* **High-Level KPIs:** Quickly view total crime incidents, weapons used, and severity levels.
* **Geographic Analysis:** Bar charts displaying the number of incidents across different city districts (e.g., North, South, Central).
* **Case Status Tracking:** A pie chart breaking down the current status of cases (Open, Closed, Under Investigation, Pending, Resolved).
* **Financial Impact:** An analysis of total property loss (in USD) categorized by specific crime types.
* **Interactive Filtering:** Built-in slicers allow for deep dives into specific districts or severity levels (Critical, High, Medium, Low).

---

## 📸 Project Screenshots

### 1. Interactive Dashboard
The final interactive dashboard featuring KPIs, dynamic charts, and slicers for granular data exploration.

![Dashboard](Screenshot%202026-08-14%20133401_2.png)

### 2. Cleaned Data
A look at the cleaned dataset prepared for analysis.

![Clean Data](Screenshot%202026-08-14%20164230.png)

### 3. Pivot Table Analysis
The backend Pivot Tables driving the dashboard visualizations, calculating incident counts, severity, and property loss.

![Pivot Tables 1](Screenshot%202026-08-14%20164336.png)
![Pivot Tables 2](Screenshot%202026-08-14%20164353.png)
![Pivot Tables 3](Screenshot%202026-08-14%20164410.png)

---

## 📂 File Structure
* `crime_incidents_messy (1).xlsx`: The primary Excel workbook containing the raw data, cleaned data, pivot tables, and the final dashboard.
* `README.md`: Project documentation and summary.
* Image files (Screenshots)

---

## 🚀 How to Use
1. Download the `crime_incidents_messy (1).xlsx` file from this repository.
2. Open the file in Microsoft Excel.
3. Navigate to the **Dashboard** tab.
4. Use the slicers on the left-hand side (`District`, `Severity`) to interact with the data and watch the charts update dynamically.
