# Workforce Fulfilment & Data Quality Analytics

An end-to-end workforce analytics case study exploring the difference between booked shifts and verified attendance, and identifying the operational pressures behind a deterioration in fulfilment during peak demand.

[Read the full case study report (PDF)](Workforce_Analytics_Case_Study_Report.pdf)

**Tools:** Excel, Power Query, MySQL, Power BI (DAX)

## Dataset and approach

The analysis uses five synthetic datasets covering 1,344 shift orders across eight fictional sites from 21 September to 13 December 2026. The source data was generated with AI assistance for this portfolio exercise.

- **Power Query:** cleaned and joined source records, resolved duplicate entries and reconciled attendance outcomes at order level.
- **Excel:** used PivotTables and weighted KPI calculations to validate overall, weekly, site and shift performance.
- **MySQL:** used conditional aggregation, CTEs and window functions to investigate pre-peak versus peak performance, decompose fulfilment gaps and identify week-on-week declines.
- **Power BI:** developed DAX measures and interactive reporting to review trends and operational priorities.

## Key findings

| Metric | Result |
|---|---:|
| Requested slots | 12,240 |
| Booking fill rate | 93.27% |
| Reported fulfilment | 85.82% |
| Reconciled fulfilment | 87.82% |
| Remaining fulfilment gap | 1,491 slots |

- Reconciliation identified 245 additional attended outcomes, improving reported fulfilment by 2.00 percentage points.
- During the three-week peak period, reconciled fulfilment fell by 8.69 percentage points and the remaining gap increased by 382 slots. Booking shortfalls accounted for 78.3% of that increase.
- S03 had the lowest overall reconciled fulfilment rate (82.91%); S06 had the largest overall remaining gap (252 slots) and highest no-show rate (5.83%).
- The difference between day and night shift fulfilment was only 0.31 percentage points. The descriptive comparison does not establish statistical significance.

## Dashboard previews

### Workforce overview

![Power BI workforce overview](workforce-overview.jpg)

### Peak-period investigation

![Power BI peak-period investigation](peak-period-investigation.jpg)

## Scope

This repository contains the case study report and dashboard previews. The original workbook, SQL scripts and Power BI file are retained separately. Results describe simulated data and should not be interpreted as findings about a real recruitment operation.

Tejaswisai Yerramsetti · December 2026
