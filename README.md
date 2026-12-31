# NCR Ride Booking & Business Performance Analysis

Analysis of 150,000 NCR ride bookings from 2024 to understand booking
failures, cancellations, demand and revenue. (Work in progress)

## Project Progress

- [x] Business Understanding
- [x] Data Understanding
- [x] Data Cleaning
- [x] Exploratory Data Analysis (EDA)
- [ ] SQL Analysis
- [ ] Power BI Dashboard
- [ ] Insights & Recommendations

## Completed Work

### 01. Business Understanding
- Defined the business problem, objectives, key questions and scope

### 02. Data Understanding
- Explored dataset shape, data types and missing values
- Checked duplicate rows and repeated Booking IDs
- Validated text spacing, dates, times, ratings and negative values
- Reviewed outliers

### 03. Data Cleaning
- Removed extra quotes from Booking ID and Customer ID
- Converted Date to datetime and created Hour, Day, Month and Weekday
- Kept status-related missing values instead of filling them
- Exported the cleaned dataset

### 04. Exploratory Data Analysis
- Booking performance, vehicle, time and cancellation analysis
- Pickup time, revenue, location and ratings analysis

## Key Findings

- 62% of bookings were completed
- 25% were cancelled: 18% by drivers and 7% by customers
- 7% had no driver found and 6% were incomplete
- Completed rides generated ₹4.73 crore
- Auto is the most booked vehicle type (24.95%) and top revenue contributor
- Demand peaks at 6 PM, with a smaller peak at 10 AM
- Customer cancellations rise with pickup time (Avg VTAT)
- UPI is the most used payment method (45.01% of recorded payments)

## Data Note

Some patterns suggest the dataset may be synthetic, so the findings
should not be treated as real business conclusions.

## Tools

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Planned: SQL Server, Power BI

## Tools
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Planned: SQL Server, Power BI
