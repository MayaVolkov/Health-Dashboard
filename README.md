# Maya Health Data

How do big life changes show up in the way I move? This project uses my own
iPhone step data and Planet Fitness check-ins from January 2024 to December 2026,
covering college, working two jobs, and a summer internship in Israel.

## What I did
- Parsed a 377 MB Apple Health export (864,000+ records) into a pandas DataFrame
- Filtered out readings from other people's devices that were mixed into my data
- Turned individual step readings into daily totals
- Built a dataset of 150 gym check-ins and matched it to my daily steps

## Questions I'm exploring
- Do I walk more on gym days or rest days?
- When did going to the gym become a habit?
- How did my steps change while I was living in Israel?

## Tools
Python, pandas, Google Colab

## Status
In progress. Next step: an interactive Tableau dashboard.

*Raw health data is not included for privacy.*
