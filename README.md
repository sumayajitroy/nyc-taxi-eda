## New York City Yellow Taxi Data Analysis (EDA)
An exploratory data analysis (EDA) project on 2023 NYC Yellow Taxi trip records, uncovering patterns in demand, revenue, pricing, and customer experience to help optimize taxi operations.


## Project Overview
As an analyst at an upcoming taxi operation in NYC, this project uses 2023 trip data from the NYC Taxi and Limousine Commission (TLC) to derive insights that can drive strategic decisions around service efficiency, revenue maximization, and passenger experience.

Key Focus Areas: 

Temporal Analysis — Hourly, daily, and monthly demand patterns
Financial Analysis — Revenue trends, fare-distance relationships, tip behavior
Geographical Analysis — Zone-wise trip density and pickup/dropoff hotspots
Operational Efficiency — Slow routes, busiest hours, weekday vs. weekend traffic
Pricing Strategy — Fare per mile by time, vendor, distance tier, and passenger count
Customer Experience — Tip patterns, surcharge analysis, passenger count trends


## Project Structure
NYC_Taxi_EDA/
│
├── trip_records/
│   ├── 2023-1.parquet          # Monthly trip data (12 files for Jan–Dec 2023)
│   ├── 2023-2.parquet
│   └── ...
│
├── taxi_zones/
│   ├── taxi_zones.shp          # Shapefile for geographic zone mapping
│   ├── taxi_zones.dbf
│   ├── taxi_zones.shx
│   ├── taxi_zones.prj
│   ├── taxi_zones.sbn
│   ├── taxi_zones.sbx
│   └── taxi_zones.shp.xml
│
├── nyc_taxi_2023_sampled.parquet           # Sampled combined dataset (generated)
├── EDA_NYC_Taxi_Analysis_Sumayajit_Roy.ipynb  # Main notebook
├── requirements.txt                        # Python dependencies
└── README.md                               # Project documentation


## Dataset
Source: NYC TLC Trip Record Data

The dataset contains Yellow Taxi trip records for all 12 months of 2023 in Parquet format.

FieldDescriptionVendorIDTechnology provider (1 = Creative Mobile, 2 = VeriFone)tpep_pickup_datetimeMeter engagement timestamptpep_dropoff_datetimeMeter disengagement timestamppassenger_countNumber of passengers (driver-entered)trip_distanceElapsed trip distance in milesPULocationIDPickup taxi zone IDDOLocationIDDropoff taxi zone IDRatecodeIDRate code (Standard, JFK, Newark, etc.)payment_typePayment method (Credit, Cash, etc.)fare_amountMetered faretip_amountTip (auto-populated for credit card)total_amountTotal charged to passengercongestion_surchargeNYS congestion surchargeairport_feeAirport pickup fee (LaGuardia/JFK)


## Pipeline & Methodology
1. Data Preparation & Sampling
Read all 12 monthly Parquet files
Sampled 5% of trips per hour per date to create a representative combined dataset (~250,000–300,000 rows)
Saved the combined sample as nyc_taxi_2023_sampled.parquet for reuse


2. Data Cleaning
Reset index and dropped unnecessary columns (store_and_fwd_flag)
Combined duplicate airport fee columns (airport_fee + Airport_fee) into one
Clipped negative monetary values to 0 for surcharge columns
Imputed missing passenger_count with median; filled RatecodeID with mode
Filled missing congestion_surcharge and airport_fee_combined with 0
Removed outliers: zero-distance/high-fare trips, trips >250 miles, invalid payment types, and passenger counts >6


3. Exploratory Data Analysis
# General EDA
Classified all variables into numerical and categorical types
Temporal: hourly, daily (day of week), and monthly pickup trends
Financial: monthly revenue, quarterly revenue share, fare vs. distance/duration/passengers, tip vs. distance, payment type distribution
Geographical: merged trip data with shapefile zones; plotted choropleth map of trip density by zone


# Detailed EDA
Operational Efficiency: slow route identification by speed, busiest hours, weekday vs. weekend traffic, top pickup/dropoff zones, night-hour zone analysis, pickup-to-dropoff ratios
Pricing Strategy: fare per mile by passenger count, hour, day, vendor, and distance tier (0–2, 2–5, 5+ miles)
Customer Experience: tip percentage by distance, passenger count, and hour; low vs. high tip comparison; surcharge frequency by hour and zone


4. Conclusion & Recommendations
Demand-based routing and dispatching recommendations
Strategic cab positioning across zones by time, day, and season
Data-driven pricing adjustments to maximize revenue while staying competitive



## Key Findings
Demand peaks during daytime and evening hours; airports and commercial districts are the busiest zones
Short trips (<2 miles) yield the highest fare per mile
Trip distance and duration are the strongest predictors of fare amount
Tipping behavior correlates with higher total fares; cash trips show zero tips by default
Congestion surcharges are frequently applied in high-traffic urban zones
Weekday vs. weekend demand follows distinct patterns, requiring flexible dispatch strategies



## Getting Started
Prerequisites

Python 3.8+
Jupyter Notebook or JupyterLab
2023 NYC TLC trip record Parquet files (download from TLC site)
taxi_zones shapefile folder


Installation

bash# Clone the repository
git clone https://github.com/your-username/nyc-taxi-eda.git
cd nyc-taxi-eda

## Install dependencies
pip install -r requirements.txt

## Launch the notebook
jupyter notebook EDA_NYC_Taxi_Analysis_Sumayajit_Roy.ipynb


Note: Place all 12 Parquet files in a trip_records/ folder and the shapefile files in a taxi_zones/ folder. Update the folder paths in the notebook to use relative paths, e.g., trip_records/ instead of the full Windows path.


## Dependencies
See requirements.txt for the full list of required packages.

## Author
Sumayajit Roy

## License
This project is intended for educational purposes.