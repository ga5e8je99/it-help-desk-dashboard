# IT Help Desk Dashboard

An interactive Excel dashboard that tracks 50 sample support tickets, with KPI cards, SLA tracking and trend charts. Built to show how a support team can monitor workload and performance from one workbook.

## File

`IT_Help_Desk_System.xlsx`

## Sheets

| Sheet | What it contains |
|-------|------------------|
| Dashboard | KPI cards (total, closed, open, in progress tickets) and 4 charts |
| Tickets_Data | 50 tickets: ID, date, category, priority, status, technician, resolution time, department, days open, SLA status |
| Summary_Analysis | Ticket counts and average resolution time by category |
| Technician_Performance | Per-technician totals, average and best resolution time, SLA rate |
| Chart_Data | Helper ranges that feed the charts |

## How it works

- Ticket categories: Hardware, Software, Network, Password Reset.
- Priorities: Critical, High, Medium, Low.
- SLA targets by priority: Critical 4h, High 8h, Medium 24h, Low 48h. The SLA status column compares resolution time (or days open for unresolved tickets) against the target.
- KPIs and summaries are built with Excel formulas (COUNTIF, COUNTIFS, AVERAGEIFS, MINIFS), so they update when the ticket data changes.

## Skills shown

- Excel formulas and conditional logic
- KPI and dashboard design
- SLA and ticket analysis
- Data visualization

## Note

All ticket data is sample data created for this project.

## Author

**Gamal Ahmed**: IT Support | System Administrator
