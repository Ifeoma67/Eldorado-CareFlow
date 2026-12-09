# Technical implementation and DAX

The following measures are reference definitions for Power BI Desktop. They have been checked against CSV-derived expected results but not executed in the supplied PBIX. Create each separately; reconcile existing measure names first.

```dax
Encounters = COUNTROWS(patient_wait_times_dataset)
```
```dax
Avg Doctor Wait = AVERAGE(patient_wait_times_dataset[wait_for_doctor_min])
```
```dax
Avg LOS = AVERAGE(patient_wait_times_dataset[total_los_min])
```
```dax
LWBS Rate % = DIVIDE(SUM(patient_wait_times_dataset[lwbs]), [Encounters])
```
```dax
Satisfaction Rate % = DIVIDE(SUM(patient_wait_times_dataset[patient_satisfied]), [Encounters])
```

## Model design
Single encounter-grain fact table; date typed as Date, durations as whole numbers, binary flags as whole numbers. A dedicated date dimension is recommended for production time intelligence, with a one-to-many relationship to the fact date. Do not imply this dimension is already implemented.


Open a copy of the original PBIX. Add each measure separately using Modeling > New measure. The table name below follows the supplied case study. Check existing measure names before adding duplicates.

```dax
LWBS Encounters = COALESCE(CALCULATE(COUNTROWS(patient_wait_times_dataset), KEEPFILTERS(patient_wait_times_dataset[lwbs] = 1)), 0)
```
```dax
Wait Over 30 Min % = DIVIDE(CALCULATE(COUNTROWS(patient_wait_times_dataset), patient_wait_times_dataset[wait_for_doctor_min] > 30), COUNTROWS(patient_wait_times_dataset))
```
```dax
Median Doctor Wait = MEDIAN(patient_wait_times_dataset[wait_for_doctor_min])
```
```dax
P90 Doctor Wait = PERCENTILE.INC(patient_wait_times_dataset[wait_for_doctor_min], 0.9)
```
```dax
LWBS Contribution % = DIVIDE([LWBS Encounters], CALCULATE([LWBS Encounters], REMOVEFILTERS(patient_wait_times_dataset[department])))
```
```dax
Avg Check-in = AVERAGE(patient_wait_times_dataset[checkin_time_min])
```
```dax
Doctor Wait Variance = AVERAGE(patient_wait_times_dataset[wait_for_doctor_min]) - 30
```
```dax
LWBS Variance = AVERAGE(patient_wait_times_dataset[lwbs]) - 0.02
```
Create these calculated columns separately using New column:
```dax
Wait Band = SWITCH(TRUE(), patient_wait_times_dataset[wait_for_doctor_min] <= 30, "≤30 min", patient_wait_times_dataset[wait_for_doctor_min] <= 60, "31–60 min", patient_wait_times_dataset[wait_for_doctor_min] <= 90, "61–90 min", ">90 min")
```
```dax
Wait Band Order = SWITCH(TRUE(), patient_wait_times_dataset[wait_for_doctor_min] <= 30, 1, patient_wait_times_dataset[wait_for_doctor_min] <= 60, 2, patient_wait_times_dataset[wait_for_doctor_min] <= 90, 3, 4)
```
```dax
Weekday Order = WEEKDAY(patient_wait_times_dataset[date], 2)
```
Ensure date is Date type. Sort Wait Band by Wait Band Order and day_of_week by Weekday Order. Format rates as percentages. Variance in LWBS is a percentage-point difference.

## Page 1
Retain original cards, logo, slicers and monthly encounter/wait combo chart. Add check-in to care stages. Sort weekday matrix, add encounter count tooltip where supported, use sequential background formatting. Add reporting period and scenario thresholds (30 minutes, 2% LWBS). Reduce shadows. Clear visual selection before exporting.

## Page 2
Duplicate page 1 to retain theme and slicers; remove old charts. Add four cards for LWBS encounters, wait over 30 minutes %, median and P90. Add a donut using department and LWBS encounters. Add bar chart by department using existing LWBS rate; bar chart by Wait Band using existing satisfaction rate; matrix with department, encounters, average doctor wait, LOS, LWBS rate and satisfaction rate. Apply conditional formatting. Sync department and date slicers where appropriate; label Emergency-specific cards and test slicer interactions.

## Acceptance checks (unfiltered)
1,000 rows; doctor wait 55.222 min; median 49; P90 96; 77.6% over 30 minutes; LWBS 31/1000; Emergency 25/209 and 25/31 contribution; satisfaction 197/1000. Verify all measures after adding them; DAX has not been executed in Desktop. Check filtered totals and interactions. Do not publish raw data until redistribution rights and privacy status are confirmed.

## Reporting year
Replace the CSV source in Power Query with the private 2026 CSV, retaining the existing table name. Refresh, verify date type and weekday sorting, update date slicers and export both pages. The 2024 source is preserved separately. February 29, if present, maps to February 28 in 2026; this can change daily counts.
