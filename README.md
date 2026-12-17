# PhonePe-Pulse-PowerBI-Dashboard# PhonePe Pulse Data Analytics & Visualization Dashboard

## Project Overview
This project analyzes digital payment trends, transaction volumes, state-wise performance, and user device demographics across India using the **PhonePe Pulse** dataset. An interactive 2-page dashboard was built in **Microsoft Power BI** to transform raw CSV data into actionable business insights.

## Tools & Technologies Used
* **Data Visualization:** Microsoft Power BI Desktop
* **Data Cleaning & Transformation:** Power Query Editor (ETL)
* **Dataset:** PhonePe Pulse CSV Files (`aggregated_transaction`, `aggregated_user`, `map_transaction`, `map_user`, `top_transaction`, `top_user`)

## Data Preparation (ETL Process)
1. Loaded multiple CSV files into Power BI using Power Query.
2. Removed redundant index columns and handled data type conversions (`Whole Number`, `Decimal`, `Text`).
3. Standardized state names by replacing hyphens (`-`) and ampersands (`&`) and applying proper capitalization for accurate geospatial map plotting.

## Dashboard Highlights & Key Insights

### Page 1: Transaction Analysis
* **Total Transaction Volume:** Recorded **₹121.41 Trillion** across **72 Billion** total transactions.
* **Growth Trend:** Exponential year-over-year growth in digital payment adoption from 2018 onward.
* **Top Payment Categories:** Peer-to-peer (P2P) payments and Merchant payments account for the highest transaction value.
* **Top Performing States:** Telangana, Karnataka, Maharashtra, Andhra Pradesh, and Uttar Pradesh lead in digital transaction volume.

### Page 2: User & Device Analysis
* **User Base:** Cumulative registered user count reached **5 Billion** with steady annual growth.
* **Top Mobile Brands:** Xiaomi, Vivo, Samsung, Oppo, and Realme are the dominant smartphone brands used by PhonePe customers.
* **Top Districts:** Major urban hubs like Bengaluru Urban, Pune, Thane, Jaipur, and Hyderabad drive the highest user registrations.
*
