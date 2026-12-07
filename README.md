# Vehicle Dataset Analysis – Mini Project

An end-to-end data analysis mini project on used-car listings, using **Excel** for data cleaning and preparation and **Power BI** for an interactive dashboard.

## Project Overview

This project analyzes a used-car dataset to understand how factors like year, mileage, fuel type, transmission and ownership history affect selling price. The goal is to turn raw listing data into clear, actionable insights.

## Dataset

The dataset contains details of used cars, typically including:

- **name**: car brand and model
- **year**: year of manufacture
- **selling_price**: listed price
- **km_driven**: distance driven
- **fuel**: Petrol / Diesel / CNG / LPG
- **seller_type**: Individual / Dealer / Trustmark Dealer
- **transmission**: Manual / Automatic
- **owner**: first, second, third owner and so on
- **mileage, engine, max_power, torque, seats**: technical specifications

## Tools Used

- **Microsoft Excel**: data cleaning, formatting, pivot tables
- **Power BI Desktop**: data modelling, DAX measures, dashboard

## Process

1. **Data cleaning (Excel)**: handled missing values, removed duplicates, standardized units (e.g. mileage, engine, max power) and fixed data types.
2. **Analysis**: explored price trends by brand, year, fuel type, transmission and owner type.
3. **Visualization (Power BI)**: built an interactive dashboard with KPI cards, charts and slicers.

## Dashboard Overview

The Power BI report has three interactive pages:

1. **Brand & Model Insights**: fleet snapshot, brand-wise average price, ownership table, a decomposition tree (Fuel → Transmission → Price Range → Brand) and vehicle composition donuts.
2. **Ownership & Performance**: listing distribution by owner type, average mileage, average torque and average max power, with fuel slicers.
3. **Overview & Insights**: headline KPIs, KM driven by year, listings by price range and transmission, and a KM vs. selling price scatter plot, with brand and fuel slicers.

## Key Insights

### Dataset at a glance
- **6,926 listings** across **32 brands** and **2,038 models**, with cars from **1983 to 2020**.
- **Average selling price:** ₹517.27K
- **Average mileage:** 19.46 kmpl, **average torque:** 161.37, **average max power:** 87.56

### Brand & price
- **Lexus** has the highest average selling price, followed by **Volvo, BMW, Jaguar, Land Rover and Audi**. Premium European and Japanese luxury brands dominate the top of the price range.

### Fuel & transmission
- **Diesel cars (₹639.7K avg) sell for about 70% more than petrol cars (₹375.7K avg).**
- Within petrol cars, **automatics average ₹810.5K versus ₹331.1K for manuals**, roughly 2.4x higher.
- **Transmission mix changes sharply with price band:** low and medium segments are almost entirely manual. Automatics make up about half of the luxury segment.

### Ownership
| Owner type | Listings | Share | Avg KM driven |
|---|---|---|---|
| First owner | 4,242 | ~61% | 61,634 |
| Second owner | 1,974 | ~29% | 90,765 |
| Third owner | 536 | ~8% | 100,180 |
| Fourth & above | 169 | ~2% | 107,120 |
| Test drive car | 5 | <0.1% | 14,631 |

- **Over 60% of listings are first-owner cars**, and listings fall steeply as owner count rises.
- **Average KM driven rises with each additional owner**, from about 62K km (first owner) to about 107K km (fourth owner and above). The overall average is about 74K km.
- Test drive cars are very rare but have the lowest mileage.

### Usage & depreciation
- **Selling price drops sharply as KM driven increases.** Most listings are high-mileage cars with low prices, and the high-priced cars are mostly low-mileage.
- **Most listed cars were manufactured around 2010–2018**, with total KM driven peaking around 2012–2013. The drop after 2018 reflects the small number of recent listings.

### Data quality note
- The scatter plot shows a few extreme outliers (for example, about 10M km on a single listing). These are likely data-entry errors and could be cleaned or capped in future iterations.<img width="986" height="762" alt="Screenshot 2026-12-07 155522" src="https://github.com/user-attachments/assets/1c48d966-8477-4efa-8fe7-a263668585fe" />
<img width="988" height="761" alt="Screenshot 2026-12-07 155453" src="https://github.com/user-attachments/assets/1e3e3213-7380-4886-840c-88a4fa0e7392" />
<img width="1314" height="855" alt="Screenshot 2026-12-07 155417" src="https://github.com/user-attachments/assets/e19f3ad9-152a-4d08-a29c-bd5eb00810db" />

