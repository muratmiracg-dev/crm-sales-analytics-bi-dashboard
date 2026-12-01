TABLEAU CRM DASHBOARD

1. Place CRM_Sales_Dashboard.twb and crm_monthly.csv in the same folder, then open the workbook.
2. If prompted, Edit Connection and select crm_monthly.csv.
3. Add crm_rep_performance.csv and crm_lead_sources.csv as related logical tables on Month.
4. Filter the month with the table-calculation field "Month Key Filter" (single value), NOT with
   Month Key itself. A Month Key dimension filter removes the other months before table
   calculations run, so "New Leads PY" and "Won Revenue PY" (LOOKUP ..., -12) return blank.
   Keep Month (month level) in the view; the PY fields compute Table (down) along it.
5. Build KPI sheets for New Leads, Won Revenue, Pipeline and Win Rate; show Target and PY in labels.
6. Add revenue line chart, funnel bars, rep revenue-vs-target bars and lead-source table to the dashboard.
7. Modern dark palette: #07111F background, #101D2E panels, #24C7D9 leads, #39D98A revenue, #4F7CFF pipeline, #FFB547 rates.
