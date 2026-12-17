# Excel Project Tracker: Website Launch

A simple project management tracker built in Excel, using sample data.

## Features
- Task sheet with owners, dates, status drop-down, budget and actual cost
- Automatic health flag (Complete, Overdue, Due soon, On track)
- Weekly Gantt chart using conditional formatting
- Dashboard with progress, earned value (PV, EV, CPI, SPI) and owner summary
- Task lookup by ID

## Formulas used
SUM, AVERAGE, MAX, COUNTA, COUNTIF, COUNTIFS, SUMIFS, SUMPRODUCT, IF, IFS, IFERROR,
AND, OR, VLOOKUP, INDEX, MATCH, MINIFS, TEXTJOIN, TEXT, TODAY, NETWORKDAYS, WORKDAY

## How to use
1. Open `Project_Tracker.xlsx` in Excel 2019 or Microsoft 365.
2. Update Status, % Done and Actual on the Tasks sheet.
3. Review the Dashboard. Pick a task ID in the yellow cell to look it up.

## Notes
- All names and figures are made up.
- Results that use TODAY() change daily.
- Planned value assumes each task's cost is spread evenly over its calendar days.
