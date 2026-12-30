# Mumbai’s Two Major Airports: How Traffic Changed in One Year

A Power BI dashboard on Chhatrapati Shivaji Maharaj International Airport (CSMIA) and Navi Mumbai International Airport (NMIA), which started commercial flights on 25 December 2025.

![Dashboard](dashboard.png)

## Objectives

1. Compare CSMIA's passenger, flight and cargo traffic in 2026 with the same months of 2025.
2. Track monthly traffic growth at NMIA since it opened.
3. Measure each airport's share of Mumbai's traffic.
4. Find out whether combined traffic grew.
5. Compare changes in domestic and international traffic.
6. Present the findings in a Power BI dashboard.

## Key findings (January–November, 2026 vs 2025)

| Measure | CSMIA 2025 | CSMIA 2026 | NMIA 2026 | Combined 2026 | Combined change |
|---|---|---|---|---|---|
| Passengers | 50.65M | 47.30M | 4.24M | 51.54M | +1.8% |
| Flights | 302,874 | 288,603 | 33,528 | 322,131 | +6.4% |
| Cargo (tonnes) | 831,335 | 850,196 | 33,679 | 883,875 | +6.3% |

- CSMIA's passenger traffic fell 6.6%, while the two airports together grew 1.8%.
- NMIA handled 8.2% of Mumbai's passengers, rising to about 10.8% in November.
- Domestic passengers grew 4.1% and international passengers fell 3.9%.
- NMIA's international flights began on 15 July 2026.

These figures show how traffic changed after NMIA opened. They do not prove that the new airport caused all of the change.

## Data

- Source: [AAI Traffic News](https://www.aai.aero/business-opportunities/aai-traffic-news), monthly passenger, aircraft movement and freight reports.
- Period: January 2025 to November 2026. The 2025 comparison months come from the previous-year columns in the later reports.
- July note: in the extracted workbook, the July 2026 passenger and freight sheets were mixed up. July passengers were taken from the sheet labelled freight, and July cargo (2025 and 2026) was derived from year-to-date totals.

## Tools

Power BI (Power Query and DAX) and Excel.

## Files

- `Mumbai_Airport_Dashboard_final.pbix`: the Power BI report
- `mumbai_airports_data.xlsx`: the cleaned monthly data
- `dashboard.png`: a preview of the dashboard
