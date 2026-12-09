# Data dictionary

Grain: one supplied encounter per row; 1,000 rows, 16 fields. Identifier is not proof of anonymisation.

| Field | Type | Meaning |
|---|---|---|
| `patient_id` | Text | Supplied record identifier; unique in this file |
| `date` | Date | Encounter date |
| `day_of_week` | Text | Recorded weekday |
| `hour_of_arrival` | Integer | Arrival hour (0–23 clock) |
| `department` | Text | Hospital department |
| `visit_type` | Text | Referral, Walk-in or Scheduled |
| `insurance_type` | Text | Insurance category; scenario-specific |
| `acuity_level` | Text | Low, Medium or High acuity |
| `checkin_time_min` | Integer (minutes) | Check-in duration |
| `triage_time_min` | Integer (minutes) | Triage duration |
| `wait_for_doctor_min` | Integer (minutes) | Wait to see doctor |
| `consultation_time_min` | Integer (minutes) | Consultation duration |
| `discharge_time_min` | Integer (minutes) | Discharge duration |
| `total_los_min` | Integer (minutes) | Total recorded length of stay |
| `lwbs` | Integer | Recorded left-without-being-seen flag (0/1) |
| `patient_satisfied` | Integer | Recorded satisfaction flag (0/1) |
