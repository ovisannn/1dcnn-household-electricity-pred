##Data Exploration

### Data Types

```
Global_intensity         float64
Sub_metering_1           float64
Sub_metering_2           float64
Sub_metering_3           float64
```


### Data Exploration

```
Shape: (2075259, 7)
Range: 2006-12-16 17:24:00 - 2010-11-26 21:02:00
duplicate timestamps: 0
Absent timestamp: 0
```


### Missing Fraction

the missing fraction of each column have same value.

```
Global_active_power      0.012518
Global_reactive_power    0.012518
Voltage                  0.012518
Global_intensity         0.012518
Sub_metering_1           0.012518
Sub_metering_2           0.012518
Sub_metering_3           0.012518
```


### Time Gap Length

```
Gap lengths in minutes: 
count      71.000000 //gaps count in the data
mean      365.901408 //gap mean	
std      1251.468043 //gap distribution
min         1.000000 //shortest gap
25%         1.000000
50%         1.000000
75%         3.000000
max      7226.000000 //longest gap
Name: Global_active_power, dtype: float64
```

- if 1 day have 1440 minutes, the longest gap occur for around 5 days
- the median of the gap is 1 (50%) but the mean is 366. it means the gap distribution is left skewed
-