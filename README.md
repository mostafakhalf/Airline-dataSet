# ✈️ Airline Data Analysis

## 📌 Project Overview

This project presents an analysis of airline flight data to understand flight prices and identify patterns related to airlines, flight routes, travel classes, departure and arrival times, stops, and flight duration.

The project uses **Microsoft Excel** for data cleaning, Pivot Tables, and data visualization, followed by **Power BI** to create an interactive dashboard for exploring flight prices and flight characteristics.

The analysis provides a practical overview of airline pricing and helps identify differences between airlines, classes, routes, and flight characteristics.

---

## 🎯 Project Objectives

The main objectives of this project are to:

- Analyze flight prices across different airlines.
- Compare flight prices between Business and Economy classes.
- Analyze the number of stops in flights.
- Study departure and arrival time patterns.
- Compare average flight duration across source cities.
- Identify the most expensive and least expensive flights.
- Analyze common routes between source and destination cities.
- Build an interactive Power BI dashboard for deeper exploration.

---

## 🛠️ Tools Used

- **Microsoft Excel**
- **Pivot Tables**
- **Pivot Charts**
- **Data Cleaning**
- **Microsoft Power BI**

---

## 📂 Project Structure

```text
Airline-Data-Analysis
│
├── Data
│   └── Airline_Dataset.csv
│
├── Excel
│   └── Airline_Analysis.xlsx
│
├── PowerBI
│   └── Airline_Dashboard.pbix
│
├── excel-analysis-part1.png
├── excel-analysis-part2.png
└── powerbi-dashboard.png
```

---

# 📊 Dataset

The dataset contains information about airline flights, routes, schedules, travel classes, flight duration, remaining days before departure, and flight prices.

## Dataset Columns

| Column | Description |
|---|---|
| Column1 | Row arrangement or index |
| Airline | Airline operating the flight |
| Flight | Flight code |
| Source City | City where the flight starts |
| Departure Time | Time period when the flight departs |
| Stops | Number of stops during the flight |
| Arrival Time | Time period when the flight arrives |
| Destination City | City where the flight lands |
| Class | Travel class |
| Duration | Total flight duration |
| Days Left | Number of days remaining before departure |
| Price | Flight ticket price |

---

# 🧹 Data Cleaning

The dataset was prepared before performing the analysis.

The cleaning stage focused on preparing the data for analysis and visualization and ensuring that the required columns could be used effectively in Excel and Power BI.

The cleaned dataset is available in:

```text
Data/Airline_Dataset.csv
```

---

# 📗 Excel Analysis

Microsoft Excel was used to perform the initial analysis through **Pivot Tables** and **Pivot Charts**.

## 1. Total Price by Airline

A Column Chart was created to compare the total flight price for each airline.

The analysis shows that **Vistara** has the highest total price, followed by **Air India**, while the remaining airlines have lower total values.

![Total Price by Airline](excel-analysis-part1.png)

---

## 2. Total Price by Class

A Pie Chart was created to analyze the distribution of total flight prices between travel classes.

The analysis showed:

- **Business Class: 78%**
- **Economy Class: 22%**

This indicates that Business Class represents the larger share of the total price value in the analyzed data.

---

## 3. Total Stops

A Pie Chart was used to analyze flights according to the number of stops.

The distribution was:

- **One Stop: 84%**
- **Zero Stops: 12%**
- **Two or More Stops: 4%**

This shows that most flights in the dataset contain one stop.

---

## 4. Departure Time by Source City

A Column Chart was created to analyze the number of flights departing from different source cities according to departure time.

The source cities include:

- Bangalore
- Chennai
- Delhi
- Hyderabad
- Kolkata
- Mumbai

Departure periods include:

- Afternoon
- Early Morning
- Evening
- Late Night
- Morning
- Night

This analysis helps identify common departure periods for different source cities.

---

## 5. Average Flight Duration

A Horizontal Bar Chart was created to compare the average flight duration across different source cities.

The analysis allows comparison between:

- Kolkata
- Hyderabad
- Delhi
- Chennai
- Bangalore
- Mumbai

This provides an overview of differences in average flight duration between cities.

---

## 6. Arrival Time by Destination City

A Column Chart was used to analyze the number of flights arriving at different destination cities according to arrival time.

This helps understand arrival patterns across different destinations.

---

## 7. Top 10 Flight Prices

A Column Chart was created to identify the **10 flights with the highest prices**.

This analysis helps identify the most expensive flights in the dataset.

---

## 8. Bottom 10 Flight Prices

A Column Chart was created to identify the **10 flights with the lowest prices**.

This provides a comparison between the most and least expensive flights.

---

## 9. Source City vs Destination City

A Pivot Chart was created to analyze the relationship between source cities and destination cities.

This helps identify common flight routes and compare the number of flights between different city pairs.

Examples include routes such as:

- Mumbai → Delhi
- Delhi → Chennai

---
# 📸 Excel Analysis Preview

<img src="excel-analysis-part1.png" alt="Excel Analysis Part 1" width="100%"><img src="excel-analysis-part2.png" alt="Excel Analysis Part 2" width="100%">

---

# 📊 Power BI Dashboard

Power BI was used to transform the airline analysis into an interactive dashboard.

The dashboard allows users to filter the data and dynamically explore airline prices and flight characteristics.

---

## 🎛️ Interactive Filters

The dashboard contains several **Slicers**:

- Airline
- Class
- Departure Time
- Arrival Time

These filters allow users to select specific conditions and dynamically update the dashboard visualizations.

For example, users can select a specific airline, class, and departure time to analyze only the relevant flights.

---

## 📌 KPI Cards

The dashboard contains three main KPI Cards:

### Count of Airlines

**6**

Represents the number of airlines included in the dataset.

### Count of Flights

**820**

Represents the number of flights included in the analyzed data.

### Total Price

**Approximately 2 Billion**

Represents the total flight price value in the dataset.

---

## 📈 Power BI Visualizations

### 1. Total Price by Airline

A Column Chart compares the total flight price across airlines.

**Vistara** has the highest total price, followed by **Air India**.

---

### 2. Total Price by Class

A Donut Chart shows the distribution of total flight prices by travel class.

- Business: **79.27%**
- Economy: **20.73%**

Business Class represents the majority of the total price value in the Power BI analysis.

---

### 3. Total Price by Flight

A Horizontal Bar Chart compares the total price of different flights.

Among the flights displayed, **UK-706** has the highest total price.

Other high-value flights include:

- UK-832
- UK-720
- UK-828
- UK-822
- UK-808
- UK-836

---

### 4. Departure Time Analysis

A Donut Chart analyzes flights according to departure time periods:

- Afternoon
- Early Morning
- Evening
- Late Night
- Morning
- Night

This visualization provides an overview of the distribution of flights across different departure periods.

---

### 5. Arrival Time Analysis

A Donut Chart analyzes flight arrivals according to arrival time.

The visualization can be dynamically affected by the **Arrival Time slicer**, allowing users to analyze specific arrival periods.

---

# 📸 Power BI Dashboard Preview

![Power BI Dashboard](powerbi-dashboard.png)

---

# 💡 Key Insights

Based on the analysis, several observations can be identified:

- Vistara has the highest total flight price among the airlines analyzed.
- Air India ranks second in total flight price.
- Business Class represents the majority of total flight price value.
- Most flights in the dataset have one stop.
- Flight prices vary significantly between different airlines and flights.
- Flight duration varies across different source cities.
- Flight routes can be analyzed by comparing source and destination cities.
- Power BI provides interactive filtering that allows users to explore the data from different perspectives.

---

# 🔄 Excel vs Power BI

## Excel

Excel was mainly used for:

- Data cleaning
- Pivot Tables
- Pivot Charts
- Initial data exploration
- Detailed comparisons

## Power BI

Power BI was used for:

- Interactive dashboards
- KPI Cards
- Slicers
- Dynamic filtering
- Interactive visual analysis

The main advantage of Power BI is that users can interact with the dashboard and change the displayed results based on selected filters.

For example:

```text
Airline → Air India
Class → Business
Departure Time → Morning
```

The dashboard automatically updates the related charts and KPIs based on the selected filters.

---

# 🔄 Project Workflow

```text
Raw Airline Data
        ↓
Data Cleaning
        ↓
Prepared Dataset
        ↓
Excel Pivot Tables
        ↓
Excel Pivot Charts
        ↓
Data Analysis
        ↓
Power BI Dashboard
        ↓
Interactive Business Analysis
```

---

# 🚀 Project Outcome

This project demonstrates an end-to-end approach to analyzing airline flight data using **Excel and Power BI**.

It combines data cleaning, Pivot Table analysis, data visualization, KPI reporting, and interactive dashboard development to provide insights into airline prices, flight classes, routes, stops, schedules, and flight duration.