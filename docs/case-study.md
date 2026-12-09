# Analytical case study

## Context and method
The supplied hospital scenario was rebranded Eldorado CareFlow for this portfolio. The analysis uses one row per supplied encounter and compares departments, arrival periods, care stages and waiting-time cohorts. Rates use all recorded encounters in the relevant filter context. No causal model was fitted.

## Departmental results
| Department | Encounters | Mean wait (min) | Mean LOS (min) | LWBS count | LWBS rate | Satisfaction |
|---|---:|---:|---:|---:|---:|---:|
| Cardiology | 186 | 56.2 | 153.3 | 2 | 1.1% | 9.7% |
| Emergency | 209 | 86.2 | 205.1 | 25 | 12.0% | 3.3% |
| Orthopedics | 185 | 50.5 | 140.2 | 3 | 1.6% | 17.3% |
| Outpatient | 210 | 37.7 | 110.2 | 0 | 0.0% | 36.2% |
| Pediatrics | 210 | 45.2 | 117.4 | 1 | 0.5% | 30.5% |

## Waiting-time distribution and experience
| Wait band | Encounters | Recorded satisfaction |
|---|---:|---:|
| ≤30 min | 224 | 44.2% |
| 31–60 min | 426 | 21.1% |
| 61–90 min | 235 | 3.4% |
| >90 min | 115 | 0.0% |

Mean doctor wait is 55.222 minutes; median 49 and P90 96. The doctor-wait stage is the largest mean component of LOS. Arrival hours 10–13 show higher mean waits than most other hours; this does not establish peak demand or inadequate staffing.

## Operational action plan
| Priority | Proposed action | Evidence needed / monitoring |
|---|---|---|
| 1 | Validate LWBS definition and coding | Source timestamps, attendance outcomes and data-owner sign-off |
| 2 | Review Emergency flow | Arrival volume, acuity, staffing, treatment spaces and downstream capacity |
| 3 | Investigate doctor-wait delays | Stage timestamps and process mapping |
| 4 | Monitor experience and delay | Median, P90, LWBS and satisfaction by department and acuity |

## Limitations
The scenario is not representative of NHS activity; insurance categories differ from typical NHS reporting. No staffing, clinical outcomes or verified survey methodology are supplied. Associations cannot establish causality. The scenario benchmarks are not NHS standards. No intervention outcomes have been measured.
