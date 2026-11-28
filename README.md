# NYC Citi Bike Analysis: August 2019

How, when and by whom New York's Citi Bikes are used, based on all **2.34 million trips** from August 2019. The data was prepared in Python (pandas) and visualised in Tableau.

### 📊 [View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/michael.xie/viz/CitiBikeNYCAugust2019Analysis/CitiBikeDataAnalysisChallenge)

## Key findings

- **Most rides are short.** The median trip is **11 minutes**; three quarters of trips end within 20 minutes and 90% within 30.
- **Weekday riding follows the commute.** On weekdays, trips peak at **8 a.m. and 5–6 p.m.** At weekends the busiest period is a broad plateau from midday to 4 p.m.
- **Members commute; non-members explore.** Annual members make **81%** of trips and ride a median of **10 minutes**. Non-members (single-ride and day-pass users) ride twice as long (**20 minutes**), and on a daily-average basis **45%** of their riding happens at weekends, against 23% for members.
- **Trip length differs by reported gender.** Median trips are **10 minutes for men, 12 for women and 20 when gender isn't reported**. Gender was self-reported, and 85% of the "not reported" trips are by non-members, which explains their longer rides.
- **A small part of the fleet does a lot of the work.** About 14,000 bikes were used, with a median of 154 trips each, but about **1,500 bikes (11%) made 300 or more trips**, twice the typical bike. Those are the natural first candidates for maintenance.

## Dashboard

The Tableau story walks through these questions in order. *(Images are exported from the published dashboard.)*

**Overview:** headline numbers and a heatmap of trips by day of the week and hour of the day.

![Overview: headline numbers and weekday-by-hour heatmap](images/overview.png)

**How long are trips?** The distribution of trip lengths, with the median marked.

![Trip length distribution](images/trip_length.png)

**Does trip length differ by group?** Each line shows how one group's trips are spread across trip lengths, so groups of different sizes can be compared fairly.

![Trip length by reported gender](images/trip_length_by_gender.png)

**Who rides when?** Each group's share of its weekly riding by day, using daily averages because August 2019 had five Thursdays, Fridays and Saturdays but only four of the other days.

![Members vs. non-members by day of the week](images/members_vs_non_members.png)

**When are the peaks?** Average trips per hour, weekdays against weekends.

![Peak hours: weekday vs. weekend](images/peak_hours.png)

**Which bikes need attention?** How many trips each bike made, with the heavily used bikes highlighted.

![Trips per bike, with high-use bikes highlighted](images/bike_usage.png)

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
