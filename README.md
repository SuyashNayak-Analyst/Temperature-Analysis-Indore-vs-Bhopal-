🌤️ Weather Data Analysis (Python + NumPy)
📌 Project Overview

This project analyzes daily temperature data for 30 days using Python and NumPy.
It demonstrates how to calculate useful weather insights such as average temperature, hottest/coldest days, days above average, and more.
Additionally, it compares temperatures between two cities and calculates 7-day moving averages.

🚀 Features

✅ Generate random daily temperature data for 30 days

✅ Calculate average, hottest, and coldest day temperatures

✅ Count days above average and freezing days (<0°C)

✅ Compute 7-day moving average

✅ Compare average temperature of two cities

✅ Display results in a clean, table-like format

👉 This output will change every time you run because we are generating random temperatures with np.random.randint().
📊 Example Output
============================================================
📊 Temperature Analysis Report
============================================================
Metric                         Value
------------------------------------------------------------
Average Temperature            29.83 °C
Hottest Day                    Day 18 (44 °C)
Coldest Day                    Day 6 (11 °C)
Days Above Avg Temp            15
Freezing Days (<0°C)           0
------------------------------------------------------------
7-Day Moving Average (first 10 values):
[25.86 27.29 25.86 24.29 25.   26.29 24.71 25.  25.14 27.71]
------------------------------------------------------------
🌍 City Comparison
------------------------------------------------------------
City 1 Avg Temp                29.83 °C
City 2 Avg Temp                27.30 °C
Which is hotter?               City 1
============================================================

🛠️ Tech Stack

Python

NumPy