## Data Explanation

Measurements of electric power consumption in one household with a one-minute sampling rate over a period of almost 4 years (Hebrail, 2006).

| Column | Example | Meaning | Unit |
|---|---|---|---|
| `Date` | 16/12/2006 | Date of the reading (day/month/year) | - |
| `Time` | 17:24:00 | Minute of the reading | - |
| `Global_active_power` | 4.216 | Power consumed by the house (**target**) | kW |
| `Global_reactive_power` | 0.418 | Power that does no useful work | kVAR |
| `Voltage` | 234.84 | Average supply voltage | V |
| `Global_intensity` | 18.4 | Average current | A |
| `Sub_metering_1` | 0 | Kitchen | Wh |
| `Sub_metering_2` | 1 | Laundry room | Wh |
| `Sub_metering_3` | 17 | Water heater and air conditioner | Wh |

## Main Objectives
The goal is to measure how much a 1D CNN can beats simple methods at forecasting one household's next 24 hours.

## Main Qestion
Can a casual 1D-CNN forecast hourly household power for the next 24 hrs better than naive,linear, LSTM, and BiLSTM?

## References
```angular2html
Hebrail, G. & Berard, A. (2006). Individual Household Electric Power Consumption [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C58K54.
```

---
### Disclaimer
No LLM model used to produce the code and the idea. I just want to explore in this domain of research.
