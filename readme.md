<h1>Chicago-bike-share-Analytics</h1>
<img src="Analysis/divvy-bike-1.jpg" alt="divvy">

Tools :
1. Tableau
2. Google spreadsheets
3. Google BigQuery

<h3> Project Overview </h3>
This projects aims to capture dynamics and key performance indicators for Divvy bike share in chicago to enhance the membership by understanding the demography for casual riders with time and location.

Overall goal is to provide recommendations to enhance the user engagement to buy membership through targeted marketing strategies

<h3>Data sources </h3>
Primarily I extracted the data using python code from the <a href="https://divvy-tripdata.s3.amazonaws.com/index.html" target="_blank" title="Opens in new tab">Divvy Trip Data source</a> targetting the 2023
from January to December consisting of more than million records.

<h3> Extract, Load, Tranform  </h3>
Due to massive data , I utilised Google BigQuery by integrating my Drive with the Dataset section to extract all the required data into the Tables. I utilised UNION operator to combine all the data across January 2023 to December 2023. I throughly checked for misspellings and outliers where the ride exceeds more than 1440 minutes and account for the NULL values as well.
Overall the ride duration calculated in minutes and columns indicating day of week and month for rides.

<h3> Exploratory Data analysis</h3>

The most bike type subject to rides are found to be electric bike where <b>19.32%</b> for casual riders and <b> 32.22% </b> for members.
<br><br>
Further demographics showed that the members had more number of rides <b>(64.06%)</b> than casual <b>(35.6%)</b>

Suprisingly, the average ride length for casual riders higher <b>(20.71 minutes)</b> than members <b>(12.07 minutes)</b>

Here is a quick overview of the exploratory data analysis:
<img src="Analysis/distribution.png" alt="divvy">

<h3>Data extraction and preprocessing</h3>


📋 Merging all Source Data in Google BigQuery 

```sql
-- Combining all monthly data from 2023

CREATE OR REPLACE TABLE `bikeshare-divvy-project-sumukh.divvy_project_23_25.all_2023_divvy_trips` AS
(
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202301-divvy-tripdata`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202302-divvy-tripdata`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202303-divvy-tripdata`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202304-divvy-tripdata`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202305-divvy-tripdata_1`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202305-divvy-tripdata_2`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202306-divvy-tripdata_1`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202306-divvy-tripdata_2`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202307-divvy-tripdata_1`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202307-divvy-tripdata_2`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202308-divvy-tripdata_1`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202308-divvy-tripdata_2`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202309-divvy-tripdata_1`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202309-divvy-tripdata_2`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202310-divvy-tripdata_1`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202310-divvy-tripdata_2`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202311-divvy-tripdata`
  UNION ALL
  SELECT * FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.202312-divvy-tripdata`
);
```
Output:
<img src="Analysis/1.png" alt="divvy">



<h3> Data transformation </h3>


```sql

CREATE OR REPLACE TABLE `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trips_2023_union` AS
SELECT
  ride_id,
  rideable_type,
  started_at,
  ended_at,
  ROUND(TIMESTAMP_DIFF(ended_at, started_at, SECOND) / 60, 1) AS ride_mins, 
  EXTRACT(DAYOFWEEK FROM started_at) AS dow_num,                              
  EXTRACT(MONTH FROM started_at)     AS mon_num,                              
  start_station_name,
  start_station_id,
  end_station_name,
  end_station_id,
  start_lat,
  start_lng,
  end_lat,
  end_lng,
  member_casual
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.all_2023_divvy_trips`;
```

Output:
<img src="Analysis/2.png" alt="divvy">


<h3>Data filtering</h3>

```sql

CREATE OR REPLACE TABLE `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3` AS
SELECT *
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trips_2023_union`
WHERE ride_mins > 0
  AND ride_mins < 1440; 

```

<h3>Counts of Rides by Rider Type (Members/Casual):</h3>

To calculate the number of riders and percentage based on riders type :

```sql
Select 
    member_casual,
    COUNT(*) AS count_rides,
    ROUND(COUNT(*) * 100 / SUM(COUNT(*)) OVER (), 2) AS percent
from 
  `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
GROUP BY 
    member_casual
ORDER BY
    count_rides DESC;

```

**Output:**

| Rider Type | Number of Rides | Percentage |
|------------|-----------------|------------|
| Member     | 3,653,901      | 64.04%     |
| Casual     | 2,051,373      | 35.96%     |


<h3> Member riders count  by Bike category</h3>

```sql

SELECT rideable_type,
            COUNT(*) AS member_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE ride_mins > 0
    AND ride_mins < 1440
    AND member_casual = 'member'
GROUP BY rideable_type

```

**Output:**

| Bike Type | Member Rides |
|-----------|--------------|
| Electric Bike | 1,838,288 |
| Classic Bike | 1,815,613 |

<h3> Casual riders count  by Bike category </h3>

```sql

SELECT rideable_type,
            COUNT(*) AS casual_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE ride_mins > 0
    AND ride_mins < 1440
    AND member_casual = 'casual'
GROUP BY rideable_type

```

**Output:**

| Bike Type | Casual Rides |
|-----------|--------------|
| Electric Bike | 1,102,137 |
| Classic Bike | 872,447 |
| Docked Bike | 76,789 |



</h3>Bike Type Usage and Rider Type Percentages</h3>

To calculate the count of rider type for different types of bikes :


```sql

SELECT
  member_casual,
  rideable_type,
  COUNT(1) AS total_rides,
  ROUND(100 * COUNT(1) / SUM(COUNT(1)) OVER (), 2) AS ride_percentage,  
  COUNT(DISTINCT DATE(started_at)) AS total_unique_dates,               
  COUNT(DISTINCT started_at) AS total_unique_timelines                  
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
GROUP BY member_casual, rideable_type
ORDER BY member_casual;

```

**Output:**

| Rider Type | Bike Type | Total Rides | Ride Percentage | Unique Dates | Unique Timelines |
|------------|-----------|-------------|-----------------|--------------|------------------|
| Casual | Docked Bike | 76,789 | 1.35% | 242 | 75,856 |
| Casual | Classic Bike | 872,447 | 15.29% | 365 | 836,440 |
| Casual | Electric Bike | 1,102,137 | 19.32% | 365 | 1,059,560 |
| Member | Classic Bike | 1,815,613 | 31.82% | 365 | 1,713,587 |
| Member | Electric Bike | 1,838,288 | 32.22% | 365 | 1,744,248 |

One thing we can observe here is the Docked bike category has been for only 242 days and rest all is for the whole year.


<h3>Round trip Analysis</h3>
To calculate the number of rides, the count of round trips, the percentage of round trips, and the count of unique dates for each member_casual category:

```sql

WITH RoundTrips AS (
  SELECT
    ride_id,
    started_at,
    ended_at,
    member_casual,
    ride_mins,
    start_station_name,
    end_station_name,
    IF(start_station_name = end_station_name, 1, 0) AS is_round_trip
  FROM
    `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
)
SELECT
  member_casual,
  COUNT(1) AS count_rides,
  SUM(is_round_trip) AS count_round_trip,
  (ROUND(SAFE_DIVIDE(SUM(is_round_trip), COUNT(1)), 2) * 100) AS rate_round_percent,
  COUNT(DISTINCT DATE(started_at)) AS count_dates
FROM
  RoundTrips
GROUP BY
  member_casual;

```

**Output:**

| Rider Type | Number of Rides | Round Trips | Round Trip Percentage | Unique Dates |
|------------|-----------------|-------------|----------------------|--------------|
| Casual     | 2,051,373       | 147,752     | 7.00%                | 365          |
| Member     | 3,653,901       | 122,876     | 3.00%                | 365          |


<h3> Average Median Ride Length</h3>
To calculate the average and median ride time for members and casual riders:

```sql

SELECT
  member_casual,
  ROUND(AVG(ride_mins), 1) AS Avg_Ride_Length,
  ROUND(APPROX_QUANTILES(ride_mins, 2)[OFFSET(1)], 1) AS median_Ride_Length
FROM
  `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
GROUP BY
  member_casual;

```

**Output:**

| Rider Type | Average Ride Length (min) | Median Ride Length (min) |
|------------|--------------------------|--------------------------|
| Casual     | 20.7                     | 11.7                     |
| Member     | 12.1                     | 8.5                      |



<h3> Monthly Analysis of Trip Data - <b>Members</b> </h3>

To calculate the distribution of total trips taken each month for 2023 by <b>Members </b> and average of the ride length for each month we use:

```sql

SELECT
  mon_num AS month,                                            
  FORMAT_DATE('%B', DATE(started_at)) AS month_name,           
  COUNT(*) AS rides_taken,
  ROUND(AVG(ride_mins), 2) AS avg_ride_length_member
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trips_2023_union`
WHERE member_casual = 'member'
GROUP BY mon_num, month_name
ORDER BY mon_num;

```
**Output:**

| Month | Month Name | Rides Taken | Avg. Ride Length (min) |
|-------|------------|-------------|------------------------|
| 1     | January    | 150,293     | 10.36                  |
| 2     | February   | 147,429     | 10.72                  |
| 3     | March      | 196,477     | 10.44                  |
| 4     | April      | 279,305     | 11.70                  |
| 5     | May        | 370,646     | 13.04                  |
| 6     | June       | 418,388     | 13.20                  |
| 7     | July       | 436,292     | 13.69                  |
| 8     | August     | 460,563     | 13.77                  |
| 9     | September  | 404,736     | 13.15                  |
| 10    | October    | 360,042     | 12.15                  |
| 11    | November   | 264,126     | 11.41                  |
| 12    | December   | 172,401     | 11.45                  |


From this we can find that the average ride length is more in the Summer which gradually reduced after october.

Now lets dwelve deep into how the weekdays distribution looks like for Members


<h3> Day of the Week analysis for Members </h3>

To calculate this we use:
```sql

SELECT
  weekday_name,
  rides_taken,
  avg_ride_length_member
FROM (
  SELECT
    FORMAT_DATE('%A', DATE(started_at)) AS weekday_name,           
    CAST(FORMAT_DATE('%u', DATE(started_at)) AS INT64) AS iso_dow, 
    COUNT(*) AS rides_taken,
    ROUND(AVG(ride_mins), 2) AS avg_ride_length_member
  FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trips_2023_union`
  WHERE member_casual = 'member'
  GROUP BY weekday_name, iso_dow
)
ORDER BY iso_dow;

```

**Output:**

| Weekday    | Rides Taken | Avg. Ride Length (min) |
|------------|-------------|------------------------|
| Monday     | 494,576     | 11.90                  |
| Tuesday    | 576,754     | 12.01                  |
| Wednesday  | 586,459     | 11.93                  |
| Thursday   | 589,590     | 12.02                  |
| Friday     | 531,599     | 12.48                  |
| Saturday   | 472,860     | 13.94                  |
| Sunday     | 408,860     | 13.91                  |

</h4> Insights: </h4>

- Members take more rides on weekdays, but their average ride length is shorter compared to weekends.
- The highest number of rides occurs on Thursday, while the longest average ride lengths are on Saturday and Sunday.
- This suggests members use Divvy bikes primarily for weekday commuting, but take longer leisure rides on weekends.



<h3> Monthly Analysis of Trip Data - <b>Casual Riders</b> </h3>

To calculate the distribution of total trips taken each month for 2023 by <b>Casual riders </b> and average of the ride length for each month we use:

```sql

SELECT
  mon_num AS month,                                            
  FORMAT_DATE('%B', DATE(started_at)) AS month_name,           
  COUNT(*) AS rides_taken,
  ROUND(AVG(ride_mins), 2) AS avg_ride_length_casual
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trips_2023_union`
WHERE member_casual = 'casual'
GROUP BY mon_num, month_name
ORDER BY mon_num;

```
**Output:**

| Month | Month Name | Rides Taken | Avg. Ride Length (min) |
|-------|------------|-------------|------------------------|
| 1     | January    | 40,008      | 22.92                  |
| 2     | February   | 43,016      | 23.19                  |
| 3     | March      | 62,201      | 21.41                  |
| 4     | April      | 147,285     | 27.67                  |
| 5     | May        | 234,181     | 28.52                  |
| 6     | June       | 301,230     | 29.41                  |
| 7     | July       | 331,358     | 32.33                  |
| 8     | August     | 311,130     | 35.24                  |
| 9     | September  | 261,635     | 25.19                  |
| 10    | October    | 177,071     | 22.87                  |
| 11    | November   | 98,392      | 19.44                  |
| 12    | December   | 51,672      | 19.94                  |

</h4> Insights: </h4>

- Casual riders take significantly longer rides than members, especially in summer months.
- The number of casual rides peaks in July and August, with the longest average ride lengths also occurring during these months.
- Ride activity for casual users drops sharply in colder months, but their average ride length remains higher than members year-round.
- These patterns suggest casual riders are more likely to use Divvy bikes for leisure and tourism, particularly in warm weather.

Lets dig deep into the day of the week patterns for Casual riders

<h3> Day of the week distribution for Casual Riders </h3>

To calculate the number of rides and average ride length for casual members throughout the weekdays and weekends :

```sql

SELECT
  weekday_name,
  rides_taken,
  avg_ride_length_casual
FROM (
  SELECT
    FORMAT_DATE('%A', DATE(started_at)) AS weekday_name,           
    CAST(FORMAT_DATE('%u', DATE(started_at)) AS INT64) AS iso_dow, 
    COUNT(*) AS rides_taken,
    ROUND(AVG(ride_mins), 2) AS avg_ride_length_casual
  FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trips_2023_union`
  WHERE member_casual = 'casual'
  GROUP BY weekday_name, iso_dow
)
ORDER BY iso_dow;

```

**Output:**

| Weekday    | Rides Taken | Avg. Ride Length (min) |
|------------|-------------|------------------------|
| Monday     | 234,828     | 27.72                  |
| Tuesday    | 246,224     | 25.09                  |
| Wednesday  | 249,166     | 24.26                  |
| Thursday   | 270,612     | 24.73                  |
| Friday     | 311,925     | 27.26                  |
| Saturday   | 410,706     | 32.14                  |
| Sunday     | 335,718     | 32.76                  |

</h4> Insights: </h4>

- Casual riders take much longer rides on weekends, with Saturday and Sunday showing the highest average ride lengths.
- The number of casual rides also peaks on weekends, indicating strong leisure and recreational usage.
- Weekday ride lengths for casual users are consistently higher than those of members, but weekend durations are especially pronounced.
- These trends reinforce that casual riders use Divvy bikes primarily for longer, non-commute trips, especially during weekends.


To analyse which is most popular station for members and riders , I created four tables 
<h3>1. Count of rides taken by members from start station</h3>

```sql

CREATE TABLE divvy_project_23_25.start_station_count_members AS
SELECT start_station_name AS station_name,
            COUNT(*) AS number_of_member_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE start_station_name IS NOT NULL and member_casual='member'
GROUP BY start_station_name
ORDER BY COUNT(*) DESC;

```

<h3>2. Count of rides taken by members to end station</h3>

```sql

CREATE TABLE divvy_project_23_25.end_station_count_members AS
SELECT end_station_name AS station_name,
            COUNT(*) AS number_of_member_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE end_station_name IS NOT NULL and member_casual='member'
GROUP BY end_station_name
ORDER BY COUNT(*) DESC;

```
<h3>3. Count of rides taken by casual riders from start station</h3>

```sql

CREATE TABLE divvy_project_23_25.start_station_count_casual AS
SELECT start_station_name AS station_name,
            COUNT(*) AS number_of_casual_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE start_station_name IS NOT NULL and member_casual='casual'
GROUP BY start_station_name
ORDER BY COUNT(*) DESC;

```

<h3>4. Count of rides taken by casual riders to end station</h3>

```sql

CREATE TABLE divvy_project_23_25.end_station_count_casual AS
SELECT end_station_name AS station_name,
            COUNT(*) AS number_of_casual_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE end_station_name IS NOT NULL and member_casual='casual'
GROUP BY end_station_name
ORDER BY COUNT(*) DESC;

```

<h3> Most popular start station for members </h3>

To calcuate the most populat start station for members we use:

```sql

SELECT start_station_name,
            COUNT(*) AS number_of_member_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE ride_mins < 1440
            AND ride_mins > 0
            AND member_casual = 'member'
            AND start_station_name != 'null'
GROUP BY start_station_name
ORDER BY COUNT(*) DESC

```
**Output:**

| Start Station Name                | Number of Member Rides |
|-----------------------------------|------------------------|
| Clinton St & Washington Blvd      | 26,162                 |
| Kingsbury St & Kinzie St          | 26,127                 |
| Clark St & Elm St                 | 24,961                 |
| Wells St & Concord Ln             | 21,379                 |
| Clinton St & Madison St           | 20,566                 |
| Wells St & Elm St                 | 20,369                 |
| University Ave & 57th St          | 20,001                 |
| Broadway & Barry Ave              | 18,929                 |
| Loomis St & Lexington St          | 18,870                 |
| State St & Chicago Ave            | 18,444                 |

</h4> Insights: </h4>
- Member rides are highest at central and busy stations.
- Top stations are likely key commuter or transit hubs.

<h3> Most popular end station for members </h3>

To calcuate the most populat end station for members we use:

```sql
SELECT end_station_name,
            COUNT(*) AS number_of_member_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE ride_mins < 1440
            AND ride_mins > 0
            AND member_casual = 'member'
            AND end_station_name != 'null'
GROUP BY end_station_name
ORDER BY COUNT(*) DESC
```
**Output:**

| End Station Name                  | Number of Member Rides |
|-----------------------------------|------------------------|
| Clinton St & Washington Blvd      | 27,403                 |
| Kingsbury St & Kinzie St          | 26,337                 |
| Clark St & Elm St                 | 24,827                 |
| Wells St & Concord Ln             | 22,216                 |
| Clinton St & Madison St           | 22,070                 |
| Wells St & Elm St                 | 20,208                 |
| University Ave & 57th St          | 20,188                 |
| Broadway & Barry Ave              | 19,374                 |
| State St & Chicago Ave            | 18,993                 |
| Loomis St & Lexington St          | 18,569                 |

</h4> Insights: </h4>
- Member end rides are highest at central stations, mirroring start station trends.
- Indicates frequent commutes between major hubs.

<h3> Most popular start station for casual riders </h3>

To calcuate the most populat start station for casual riders we use:

```sql
SELECT start_station_name,
            COUNT(*) AS number_of_casual_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE ride_mins < 1440
            AND ride_mins > 0
            AND member_casual = 'casual'
            AND start_station_name != 'null'
GROUP BY start_station_name
ORDER BY COUNT(*) DESC
```
**Output:**

| Start Station Name                | Number of Casual Rides |
|-----------------------------------|------------------------|
| Streeter Dr & Grand Ave           | 45,782                 |
| DuSable Lake Shore Dr & Monroe St | 30,328                 |
| Michigan Ave & Oak St             | 22,583                 |
| DuSable Lake Shore Dr & North Blvd| 20,274                 |
| Millennium Park                   | 20,077                 |
| Shedd Aquarium                    | 17,710                 |
| Theater on the Lake               | 16,303                 |
| Dusable Harbor                    | 15,404                 |
| Wells St & Concord Ln             | 12,143                 |
| Montrose Harbor                   | 11,949                 |

</h4> Insights: </h4>
- Casual riders start most rides at lakefront and tourist locations.
- Indicates strong leisure and visitor usage.

<h3> Most popular end station for casual riders </h3>

To calcuate the most populat end station for casual riders we use:

```sql
SELECT end_station_name,
            COUNT(*) AS number_of_casual_rides
FROM `bikeshare-divvy-project-sumukh.divvy_project_23_25.divvy_trip_datav3`
WHERE ride_mins < 1440
            AND ride_mins > 0
            AND member_casual = 'casual'
            AND end_station_name != 'null'
GROUP BY end_station_name
ORDER BY COUNT(*) DESC
```
**Output:**

| End Station Name                  | Number of Casual Rides |
|-----------------------------------|------------------------|
| Streeter Dr & Grand Ave           | 49,278                 |
| DuSable Lake Shore Dr & Monroe St | 27,520                 |
| Michigan Ave & Oak St             | 23,677                 |
| DuSable Lake Shore Dr & North Blvd| 23,245                 |
| Millennium Park                   | 22,197                 |
| Theater on the Lake               | 17,562                 |
| Shedd Aquarium                    | 15,639                 |
| Dusable Harbor                    | 13,550                 |
| Wells St & Concord Ln             | 11,918                 |
| Montrose Harbor                   | 11,630                 |

</h4> Insights: </h4>
- Casual end rides concentrate at lakefront and tourist destinations.
- Patterns confirm leisure-focused usage for casual riders.

<h3>Recommendations</h3>

Based on the analysis, here are some recommendations to increase Divvy bike share membership and enhance user engagement:

1. **Targeted Marketing Campaigns:** 
   - Focus on casual riders who take longer rides, especially on weekends. Highlight the benefits of membership, such as cost savings for frequent riders.
   - Use email newsletters, in-app notifications, and social media to reach out to these users with personalized offers.

2. **Promote Membership Benefits:** 
   - Emphasize the advantages of membership during the signup process, such as discounted or free rides for short trips, which are popular among casual riders.
   - Consider offering a free trial period for new members to experience the benefits firsthand.

3. **Enhance User Experience:** 
   - Improve the onboarding process for new users, making it easier to understand the benefits of membership and how to use the bikes.
   - Ensure that the bike-sharing app is user-friendly, with clear information on bike availability, pricing, and membership benefits.

4. **Strategic Bike Placement:** 
   - Place more bikes in high-demand areas, especially near popular stations identified in the analysis.
   - Consider the installation of more bike docks and charging stations for electric bikes in these high-demand areas.

5. **Loyalty Programs:** 
   - Introduce a loyalty program for members, offering rewards such as free ride time, discounts on annual memberships, or exclusive access to new bike models.
   - Encourage existing members to refer new users by offering both parties rewards or discounts.

6. **Community Engagement:** 
   - Engage with the local community through events, sponsorships, or partnerships with local businesses to promote the bike-sharing program.
   - Consider offering group discounts or corporate memberships to encourage more sign-ups.

7. **Feedback Mechanism:** 
   - Implement a robust feedback mechanism to understand the needs and preferences of both casual and member riders.
   - Use this feedback to continuously improve the bike-sharing service and address any issues or concerns raised by users.

By implementing these recommendations, Divvy can enhance its user engagement, increase membership sign-ups, and ultimately promote sustainable transportation in Chicago.

<h3>Total Member Visits by Station</h3>

To identify the stations with the highest member activity, we calculate the total number of member visits (starts + ends) for each station. This is done by joining the start and end station count tables on the station name and summing the ride counts:

```sql
SELECT
    start_count.station_name,
    start_count.number_of_member_rides + end_count.number_of_member_rides AS total_member_visits
FROM
    divvy_project_23_25.start_station_count_members start_count
JOIN
    divvy_project_23_25.end_station_count_members end_count
ON
    start_count.station_name = end_count.station_name
ORDER BY
    total_member_visits DESC;
```

**Output (Top 10 from 25.csv):**

| Station Name                  | Total Member Visits |
|-------------------------------|--------------------|
| Clinton St & Washington Blvd  | 53,565             |
| Kingsbury St & Kinzie St      | 52,464             |
| Clark St & Elm St             | 49,788             |
| Wells St & Concord Ln         | 43,595             |
| Clinton St & Madison St       | 42,636             |
| Wells St & Elm St             | 40,577             |
| University Ave & 57th St      | 40,189             |
| Broadway & Barry Ave          | 38,303             |
| State St & Chicago Ave        | 37,437             |
| Loomis St & Lexington St      | 37,439             |

**Insights:**
- The busiest stations for members are located in central and high-traffic areas, indicating their importance for daily commutes.
- These stations are likely key transit hubs, making them strategic points for bike placement and membership promotions.
- Focusing marketing and operational efforts on these locations can help maximize member engagement and retention.

<h3>Total Casual Rider Visits by Station</h3>

To identify the stations with the highest casual rider activity, we calculate the total number of casual visits (starts + ends) for each station. This is done by joining the start and end station count tables for casual riders on the station name and summing the ride counts:

```sql
SELECT
    start_count.station_name,
    start_count.number_of_casual_rides + end_count.number_of_casual_rides AS total_casual_visits
FROM
    divvy_project_23_25.start_station_count_casual start_count
JOIN
    divvy_project_23_25.end_station_count_casual end_count
ON
    start_count.station_name = end_count.station_name
ORDER BY
    total_casual_visits DESC;
```

**Output (Top 10 from 26.csv):**

| Station Name                  | Total Casual Visits |
|-------------------------------|--------------------|
| Streeter Dr & Grand Ave       | 95,060             |
| DuSable Lake Shore Dr & Monroe St | 57,848         |
| Michigan Ave & Oak St         | 46,260             |
| DuSable Lake Shore Dr & North Blvd | 43,519        |
| Millennium Park               | 42,274             |
| Theater on the Lake           | 33,865             |
| Shedd Aquarium                | 33,349             |
| Dusable Harbor                | 28,954             |
| Wells St & Concord Ln         | 24,061             |
| Montrose Harbor               | 23,579             |

**Insights:**
- The busiest stations for casual riders are concentrated around lakefront, parks, and tourist attractions, highlighting their leisure and recreational focus.
- These stations are prime locations for attracting new casual users and promoting membership upgrades.
- Targeted marketing and service improvements at these sites can help convert casual riders into members and boost overall ridership.




Tableau Dashboard: <a href="https://public.tableau.com/app/profile/sumukh.bharadvaja.shivaram/viz/Divvy-Bike-share/Dashboard1" target="_blank" style="font-weight:bold;">[View Interactive Dashboard]</a>

<img src ='Analysis/Tableau_Dashboard.png'  alt='Dashboard'>

<hr>

<h2>My Key Takeaways & Final Thoughts</h2>
<div style="font-size: 1.05em; line-height: 1.7;">
<h3>What stood out to me</h3>
<ul>
  <li><b>Members</b> make up the majority of rides (about 64%), but <b>casual riders</b> actually take much longer trips on average. It’s clear that members use Divvy mostly for commuting, while casual riders are more about leisure and exploring the city—especially on weekends and in the summer.</li>
  <li>Electric bikes are a big hit for both groups, but especially for members. I also noticed that the busiest stations for members are right in the heart of the city, while casual riders flock to the lakefront and tourist hotspots.</li>
  <li>Round trips are more common among casual users, which makes sense for sightseeing or recreational rides.</li>
</ul>

<h3>What I’d recommend</h3>
<ul>
  <li><b>Targeted marketing</b>—I’d focus on casual riders who already love long, scenic rides. Special offers or trial memberships during summer weekends could really help convert them to members.</li>
  <li><b>Highlight the perks</b>—Make it super clear how much members can save, especially for those who ride often. Maybe even offer a free trial or a loyalty program to sweeten the deal.</li>
  <li><b>Bike placement</b>—Keep plenty of bikes and docks at the most popular stations for both groups. For casual riders, that means lakefront and tourist areas; for members, focus on commuter hubs.</li>
  <li><b>Community & feedback</b>—I’d love to see more local events, partnerships, and a simple way for riders to share feedback. That way, Divvy can keep improving and stay in tune with what users want.</li>
</ul>

<h3>Wrapping up</h3>
<p>
This project really highlighted how different groups use Divvy in their own ways. By understanding these patterns, I think Divvy can make smarter decisions , whether it’s where to put bikes, how to market memberships, or how to keep riders happy. Ultimately, it’s all about making bike sharing even more accessible, enjoyable, and sustainable for everyone in Chicago.
</p>
</div>

