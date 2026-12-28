# Maya Health Data

How do big life changes show up in the way I move? I used three years of my own
iPhone step data and gym check-ins to find out.

[![Maya Health Data dashboard](How%20my%20life%20changes%20the%20way%20I%20move.png)](https://public.tableau.com/app/profile/maya.volkov/viz/MayaHealthData/HowmylifechangesthewayImove)

*Click the image to explore the interactive version on Tableau Public.*

## What I found
- I take 27% more steps on a typical gym day (median 6,964 vs. 5,473)
- My most active month was June 2026, during my internship in Israel, when I didn't go to the gym once
- My gym habit started in August 2025, months earlier than I thought

## What I did
- Parsed a 377 MB Apple Health export (864,000+ records) with pandas
- Filtered out readings from other people's devices
- Turned individual step readings into daily totals
- Matched 153 gym check-ins to my daily steps
- Built an interactive dashboard in Tableau

## Tools
Python, pandas, Google Colab, Tableau

*Raw health data is not included for privacy.*
