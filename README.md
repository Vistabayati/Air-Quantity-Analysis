# Air Quality Analysis

A Jupyter notebook that analyzes the UCI **Air Quality** dataset (hourly
measurements of gas sensors and weather conditions in an Italian city,
March 2004 to April 2005) using pandas and matplotlib.

Dataset: https://archive.ics.uci.edu/dataset/360/air+quality

## Tasks covered

1. Check the data for missing and unreasonable values.
2. Check whether data is recorded for every hour and day, or some periods are missing.
3. Inspect the `-200` values and decide how to handle them.
4. Convert the date and time columns to proper data types.
5. Extract new features from the date: month, weekday, hour.
6. Compute average pollution by hour of day.
7. Check whether pollution differs between months.
8. Examine the relationship between temperature/humidity and pollution.
9. Visualize the findings with at least three different chart types.
10. Find the hours and months with the highest pollution.

**Analytical challenge:** can a day with some missing measurements be compared
directly with other days? The notebook answers this by comparing only reliable
days (at least 18 valid hours) and by comparing against other days using only
the same hours that were recorded.

## Data handling decisions

- `-200` is a placeholder for "no measurement", so it is replaced with `NaN`.
- `NMHC(GT)` is almost entirely missing and is dropped.
- Remaining `NaN` values are kept; `mean()` and `corr()` ignore them.
