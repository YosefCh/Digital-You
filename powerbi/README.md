# Wellness Tracker Power BI project

Open `Wellness Tracker.pbip` in Power BI Desktop. Keep the PBIP file and its
`Wellness Tracker.Report` and `Wellness Tracker.SemanticModel` folders together.

The PostgreSQL source is `localhost:5432`, database `LIVE_wellness_tracker`.
Use Database authentication and the credentials from the project's local
`config.json`. Power BI stores credentials locally; no password is saved here.

Power BI data caches and machine-specific local settings are excluded from Git.
On a new checkout, use **Home > Refresh** to load the data from PostgreSQL.

## Daily totals chart

The **Daily totals** page has a metric dropdown, a date range slicer, and a line
chart. Choose calories, sleep, exercise, activity, or a nutrition metric to
change the chart; each choice includes its unit.

The `Daily totals` import table uses the same `daily_wellness_factors` SQL as
the notebook. The query reads food definitions and combos, food logs, exercise
logs, activity logs, sleep logs, and stress logs directly in PostgreSQL, so you
do not have to import and join each of these tables manually in Power BI.
The original `public food_log` table is preserved.

Sleep is the longest valid session per wake date in Indianapolis time, minus
recorded interruptions. Missing or incomplete values remain blank. The chart
uses a categorical date axis and shows dates with no data, preserving gaps.

After changing `queries.daily_wellness_factors`, regenerate the SQL snapshot and
Power BI import definition, reopen the PBIP, then refresh:

```powershell
python powerbi/sync_daily_totals.py
```

Generated SQL: `sql/Daily_wellness_chart.sql`. The model embeds the SQL so a
checkout needs no absolute path to a local SQL file.

Project format reference:
[Microsoft Power BI Desktop projects](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview).
