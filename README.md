# NYC Citi Bike Analysis: August 2019

How, when and by whom New York's Citi Bikes are used, based on all **2.34 million trips** from August 2019. The data was prepared in Python (pandas) and visualised in Tableau.

### 📊 [View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/michael.xie/viz/CheckoutTimesforUsers_16380444871620/CitiBikeDataAnalysisChallenge)

## Key findings

- **Most rides are short.** The median trip is **11 minutes**; three quarters of trips end within 20 minutes and 90% within 30.
- **Weekday riding follows the commute.** On weekdays, trips peak at **8 a.m. and 5–6 p.m.** At weekends the peak moves to midday and the afternoon (12–4 p.m.).
- **Members commute; visitors explore.** Subscribers (annual members) make **81%** of trips and ride a median of **10 minutes**. Customers (single-ride and day-pass users) ride twice as long (**20 minutes**), and **46%** of their trips are at weekends, against 23% for subscribers.
- **About two thirds of trips are by men** (65% male, 25% female, 10% unknown). The "unknown" group is mostly customers, who often don't report their gender (43% of customer trips, against 2% of subscriber trips).
- **Usage is spread across the whole fleet.** About 14,000 bikes were used, a median of 154 trips each. The busiest bikes made over 440 trips in the month, so they're the natural first candidates for maintenance.

## Dashboard

The Tableau story walks through these questions in order:

**How long are trips?** Trip counts by length, overall and by gender. Almost all trips end within an hour, and the most common trip length is about 5 minutes.

![Checkout times for users](https://user-images.githubusercontent.com/60826549/143786631-9640d79a-7f97-4e0f-ae38-f30f59368f12.png)

![Checkout times by gender](https://user-images.githubusercontent.com/60826549/143786635-dfc2ff9e-ee32-40f9-8a2b-04e070f4c950.png)

**When do people ride?** A heatmap of trips by day of the week and hour of the day. The weekday commute peaks stand out in dark orange.

![Trips by weekday per hour](https://user-images.githubusercontent.com/60826549/143786638-64debda2-d0bc-46cf-a6a9-29b6a6916f85.png)

![Trips by gender, weekday per hour](https://user-images.githubusercontent.com/60826549/143786643-c899f2be-c88a-4d7d-9dcb-62a3676b54c4.png)

**Who rides?** Trips by user type and gender for each day of the week.

![User trips by gender per weekday](https://user-images.githubusercontent.com/60826549/143786650-80dfbe5f-23c1-457d-8bd8-d2a52adcca35.png)

**What are the peak hours?** Total trips by starting hour across the month.

![August peak hours](https://user-images.githubusercontent.com/60826549/143786656-730a99ec-9d46-4f06-a11b-3d363a67dddc.png)

**Which bikes need attention?** Bikes sized and coloured by number of trips, to prioritise maintenance.

![Bike repairs](https://user-images.githubusercontent.com/60826549/143786657-f0f72901-ec46-4370-83e0-5a9368590ea4.png)

## Ideas for further analysis

- **Station demand by time of day:** which stations are busiest, and when, to guide where bikes are rebalanced.
- **Rider maps:** start and end locations by user type, to see whether customers cluster around tourist areas.
- **Repair priority by usage time:** rank bikes by total minutes ridden rather than trip count, once very long "trips" (bikes that were probably not docked properly) are filtered out.

## Project files

| File | Purpose |
|---|---|
| `NYC_Citibike_Challenge.ipynb` | Loads the trip data, prepares it for Tableau (trip length in minutes, plus a time-formatted duration) and calculates the key findings above |
| `data/` | Where the trip data goes (not stored in git, see below) |

## How to run it

The trip data (about 430 MB) is too large for GitHub, so download it from Citi Bike:

1. Download [`2019-citibike-tripdata.zip`](https://s3.amazonaws.com/tripdata/2019-citibike-tripdata.zip) (about 820 MB) from the [Citi Bike system data page](https://citibikenyc.com/system-data).
2. Copy the three files in its `8_August` folder (`201908-citibike-tripdata_1.csv`, `_2.csv`, `_3.csv`) into a `data/` folder in this project.
3. Run the notebook:

```bash
pip install pandas jupyterlab
jupyter lab NYC_Citibike_Challenge.ipynb
```

The notebook writes `data/201908-citibike-tripdata2.csv`, the file the Tableau workbook reads.

## Tools

Python (pandas), Jupyter, Tableau Public
