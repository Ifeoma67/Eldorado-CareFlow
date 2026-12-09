# Data quality and validation

Checks independently performed against the supplied CSV:

| Check | Result |
|---|---|
| Record count | 1,000 |
| Unique supplied identifiers | 1,000 |
| Missing cells | 0 |
| LOS equals sum of five stages | 1,000/1,000 |
| Binary flags | Both fields contain 0 and 1 |
| LWBS with positive consultation duration | 31/31; unresolved |
| Recorded satisfied encounters | 197 |

Mean stage times (minutes): check-in 6.025; triage 18.459; doctor wait 55.222; consultation 44.767; discharge 20.633. Sum = 145.106, matching mean LOS.

## Exception handling
All LWBS records contain consultation durations of 22–98 minutes. Retain original values and flag the issue; do not silently recode. Ask the data owner to clarify the event definition and timestamp derivation. All LWBS records are coded unsatisfied; clarify whether satisfaction is measured or assigned. Completeness does not establish accuracy.

## Acceptance testing before publication
Compare native report totals to README values; test slicers, date ordering, zero denominators, departmental totals and wait-band ordering. Confirm the second report page exists and export actual screenshots. Verify DAX in Desktop. These report-level checks are pending.
