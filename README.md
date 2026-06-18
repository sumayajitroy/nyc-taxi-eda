#  New York City Yellow Taxi Data Analysis (EDA)

An Exploratory Data Analysis (EDA) project on the 2023 New York City Yellow Taxi trip records dataset. This project uncovers patterns in passenger demand, revenue generation, pricing behavior, operational efficiency, and customer experience to support data-driven business decisions.

---

##  Project Overview

As a data analyst for a new taxi service operating in New York City, the objective of this project is to analyze historical taxi trip data from the NYC Taxi & Limousine Commission (TLC) and generate actionable insights that can improve:

- Fleet utilization
- Revenue optimization
- Pricing strategies
- Customer satisfaction
- Operational efficiency

The analysis covers the entire year of 2023 using Yellow Taxi trip records.

---

##  Key Focus Areas

### Temporal Analysis
- Hourly demand patterns
- Daily demand trends
- Monthly and seasonal variations

### Financial Analysis
- Revenue trends
- Fare vs. distance relationship
- Tip behavior analysis
- Payment type analysis

### Geographical Analysis
- Pickup hotspot identification
- Dropoff hotspot identification
- Zone-level trip density mapping

### Operational Efficiency
- Slowest routes
- Busiest operating hours
- Weekday vs. weekend traffic patterns

### Pricing Strategy
- Fare per mile analysis
- Vendor-wise pricing patterns
- Passenger count impact on fares
- Distance tier pricing comparison

### Customer Experience
- Tip percentage analysis
- Passenger count trends
- Surcharge usage patterns

---

#  Project Structure

```text
nyc-taxi-eda/
│
├── trip_records/
│   ├── yellow_tripdata_2023-01.parquet
│   ├── yellow_tripdata_2023-02.parquet
│   ├── ...
│   └── yellow_tripdata_2023-12.parquet
│
├── taxi_zones/
│   ├── taxi_zones.shp
│   ├── taxi_zones.dbf
│   ├── taxi_zones.shx
│   ├── taxi_zones.prj
│   └── other shapefile components
│
├── NYC_Taxi_2023_EDA.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

#  Dataset

### Source

NYC Taxi & Limousine Commission (TLC)

Dataset:
Yellow Taxi Trip Records – 2023

---

## Important Features

| Column | Description |
|----------|-------------|
| VendorID | Taxi technology provider |
| tpep_pickup_datetime | Pickup timestamp |
| tpep_dropoff_datetime | Dropoff timestamp |
| passenger_count | Number of passengers |
| trip_distance | Distance traveled (miles) |
| PULocationID | Pickup location zone ID |
| DOLocationID | Dropoff location zone ID |
| RatecodeID | Trip rate category |
| payment_type | Payment method |
| fare_amount | Base fare charged |
| tip_amount | Tip amount |
| total_amount | Total amount charged |
| congestion_surcharge | NYC congestion surcharge |
| airport_fee | Airport pickup fee |

---

#  Data Processing Pipeline

## 1. Data Collection

- Loaded all 12 monthly Parquet files
- Combined yearly trip data
- Integrated NYC Taxi Zone shapefiles

---

## 2. Data Sampling

To reduce computational overhead while maintaining representativeness:

- Sampled approximately 5% of trips per hour per day
- Preserved temporal distribution
- Generated a reusable sampled dataset

---

## 3. Data Cleaning

### Missing Value Treatment

- Filled `passenger_count` using median
- Filled `RatecodeID` using mode
- Replaced missing surcharge values with 0

### Feature Engineering

- Extracted:
  - Hour
  - Day
  - Month
  - Weekday

### Data Quality Checks

- Removed unrealistic passenger counts (>6)
- Removed invalid payment types
- Removed extremely long trips (>250 miles)
- Removed zero-distance high-fare anomalies
- Corrected monetary inconsistencies

---

#  Exploratory Data Analysis

## General Analysis

### Dataset Overview

- Shape analysis
- Data type inspection
- Missing value analysis
- Statistical summaries

### Temporal Analysis

- Hourly trip volume
- Daily trip trends
- Monthly demand fluctuations

### Revenue Analysis

- Monthly revenue
- Quarterly revenue contribution
- Fare distribution

### Geographic Analysis

- Zone-wise trip density
- Pickup hotspots
- Dropoff hotspots
- Choropleth mapping

---

## Advanced Analysis

### Operational Efficiency

- Average speed by route
- Congested travel corridors
- Busiest operating hours
- Pickup/dropoff imbalance analysis

### Pricing Strategy

- Fare per mile by:
  - Hour
  - Day
  - Vendor
  - Passenger count
  - Distance category

### Customer Experience

- Tip percentage patterns
- Tip behavior by payment type
- Surcharge frequency analysis
- Passenger occupancy trends

---

#  Key Findings

### Demand Trends

- Taxi demand peaks during morning and evening rush hours.
- Airports and commercial districts generate the highest trip volumes.
- Weekday demand differs significantly from weekend demand.

### Revenue Insights

- Short-distance trips produce the highest fare per mile.
- Fare amount increases strongly with trip distance and duration.
- Revenue is concentrated in a small number of high-demand zones.

### Customer Behavior

- Credit card users contribute most tip revenue.
- Cash payments frequently record zero tips.
- Higher fares generally result in higher tip percentages.

### Operational Insights

- Traffic congestion significantly affects route efficiency.
- Certain zones consistently experience high pickup demand.
- Strategic cab placement can improve utilization rates.

---

#  Business Recommendations

### Fleet Management

- Increase taxi availability during peak demand hours.
- Deploy additional vehicles near airport zones.

### Revenue Optimization

- Focus operations on high-demand commercial areas.
- Use demand-based resource allocation strategies.

### Customer Experience

- Improve service availability in underserved zones.
- Reduce waiting times during rush hours.

### Operational Efficiency

- Optimize routes using congestion insights.
- Rebalance taxis between pickup and dropoff hotspots.

---

#  Getting Started

## Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

---

## Installation

### Clone Repository

```bash
git clone https://github.com/sumayajitroy/nyc-taxi-eda.git
cd nyc-taxi-eda
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Notebook

```bash
jupyter notebook
```

Open:

```text
NYC_Taxi_2023_EDA.ipynb
```

---

#  Required Libraries

Major libraries used:

- pandas
- numpy
- matplotlib
- seaborn
- geopandas
- shapely
- pyarrow
- jupyter

For the complete list:

```bash
pip install -r requirements.txt
```

---

#  Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Geospatial Analysis
- Data Visualization
- Business Insight Generation
- Python Data Analytics

---

#  Author

**Sumayajit Roy**

- BCA, Assam University
- Executive Diploma in AI & ML (IIIT Bangalore)
- MSc Machine Learning & Artificial Intelligence (LJMU)

GitHub: https://github.com/sumayajitroy

---

#  License

This project is intended for educational and portfolio purposes only.
