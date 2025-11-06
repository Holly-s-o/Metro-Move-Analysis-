# Metro Move Analysis Capstone Project
This project analyzes commuter patterns, trip behaviour, and service efficiency using data from the Metro Move public transport system. The goal was to uncover insights that could inform operational planning, reduce congestion, and improve rider satisfaction through data-driven decision-making.
The project combines data wrangling, visualization, and machine learning techniques to identify usage trends, peak hours, and factors affecting trip duration and station performance.

## Objectives

* Understand passenger travel behaviour and trip frequency across different routes.
* Identify the busiest routes and stations to optimize scheduling and resource allocation.
* Detect anomalies or inefficiencies affecting travel times.
* Develop predictive insights for future commuter demand.

## Dataset Description

The dataset includes details on individual metro trips and passenger information, such as:

* Trip ID and Date
* Passenger Type (Adult, Student, Senior, etc.)
* Origin and Destination Stations
* Trip Start and End Times
* Fare Type and Cost
* Travel Duration

Target Variable: Trip Duration

## Data Preprocessing

Data preparation steps included:

1. Cleaning null and duplicate records.
2. Converting timestamps into datetime objects for accurate time-series analysis.
3. Extracting features such as travel hour, weekday, and passenger type.
4. Encoding categorical variables (e.g., Station Names, Passenger Type).
5. Normalizing numerical variables for consistent model training.

```python
# Example preprocessing snippet

df['Start_Time'] = pd.to_datetime(df['Start_Time'])
df['End_Time'] = pd.to_datetime(df['End_Time'])
df['Duration'] = (df['End_Time'] - df['Start_Time']).dt.total_seconds() / 60
df['DayOfWeek'] = df['Start_Time'].dt.day_name()
df = df.dropna().drop_duplicates()
```

## Exploratory Data Analysis (EDA)

Key Insights

* Peak Hours: Commuter traffic spikes between 7–9 AM and 5–7 PM, suggesting strong weekday work commute patterns.
* Top Stations: Central Station, City Mall, and Riverside record the highest boarding and alighting volumes.
* Trip Duration: Longer travel times are associated with inter-zone trips and weekend travel.
* Passenger Type: Students and adults constitute 80% of total rides, with seniors showing consistent off-peak travel.
 
## Visualization Highlights

* Heatmap of hourly ridership trends.
* Bar charts showing passenger category distribution.
* Line charts tracking station-level demand over time.
* Geographic mapping of the busiest metro routes.

## Feature Importance

Top predictive features influencing trip duration:

1. Origin Station
2. Destination Station
3. Start Hour
4. Passenger Type
5. Day of the Week

These insights help city transport planners identify when and where service adjustments could yield the greatest efficiency gains.

## Insights & Recommendations

1. Optimize Scheduling: Increase train frequency during weekday peaks (7–9 AM, 5–7 PM).
2. Route Balancing: Redistribute capacity across overcrowded routes.
3. Passenger Segmentation: Introduce targeted fare discounts for off-peak travel to reduce congestion.
4. Predictive Planning: Use the trained model to forecast daily ridership and plan service delivery.

## Tech Stack

* Language: Python
* Libraries: Pandas, NumPy, Matplotlib, Seaborn
* Environment: Jupyter Notebook

## Next Steps

* Deploy model via Streamlit dashboard for real-time metro traffic prediction.
* Integrate geospatial data for network optimization.
* Extend analysis to multimodal transit systems (e.g., buses and trams).

## Author

**Holiness Segun-Olufemi**
Public Policy Professional | Data Scientist | Researcher
