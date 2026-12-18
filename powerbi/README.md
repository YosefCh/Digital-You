# Wellness Tracker Power BI project

Open `Wellness Tracker.pbip` in Power BI Desktop. Keep the PBIP file and its
`Wellness Tracker.Report` and `Wellness Tracker.SemanticModel` folders together.

The PostgreSQL source is `localhost:5432`, database `LIVE_wellness_tracker`.
Use Database authentication and the credentials from the project's local
`config.json`. Power BI stores credentials locally; no password is saved here.

Power BI data caches and machine-specific local settings are excluded from Git.
On a new checkout, use **Home > Refresh** to load the data from PostgreSQL.

## Daily totals chart

The **Daily totals** page uses the regular **Filters** pane:

- Under **Filters on this page**, set **Date** to apply a date range to all charts.
- Select the top line chart, then choose **Metric** under **Filters on this
  visual**. This is a single selection, initially calories; sleep, exercise,
  activity, and nutrition metrics remain available with their units.
- The food chart shows carbohydrates, protein, and fat together as stacked daily
  columns in **estimated calories (kcal)**. It multiplies each nutrient amount
  per serving by the logged servings and uses 4 kcal per gram for carbohydrates
  and protein, and 9 for fat. Foods can retain their existing portion units,
  including cups, slices, pieces, and ounces; food weight is not required.
  The tooltip includes **Logged calories (kcal)** for comparison. Estimates may
  differ from recorded label calories because of rounding, fiber, and other
  energy calculations; the report does not force these values to match.
- On **Page 1**, the full-size food chart shows daily **carbohydrate, protein,
  and fat grams** directly from the stored nutrients and logged servings.
  Hover over a day for **Total macro grams (g)**, the sum of those three
  nutrients. This is the mass of the recorded macros, excluding water and
  other food components; it does not represent the full weight of the food.
- The exercise chart compares **total recorded minutes by individual exercise**
  within the selected dates, sorted from most to least. Colors show exercise
  types, including physical therapy. Select this chart to filter by exercise
  name or type in the Filters pane. New logged exercises appear after refresh.

Chart selections stay local to each visual; the page date filter controls all
three. The report retains its current dark theme.

The `Daily totals` import table uses the same `daily_wellness_factors` SQL as
the notebook. The query reads food definitions and combos, food logs, exercise
logs, activity logs, sleep logs, and stress logs directly in PostgreSQL, so you
do not have to import and join each of these tables manually in Power BI.
The original `public food_log` table is preserved. `Exercise daily` imports
durations grouped by date, exercise name, and exercise type. `Report dates`
imports the distinct calendar dates from `Daily totals` in Power Query and
filters both import tables through one-to-many relationships. Its relationship
key is an imported date column, avoiding calculated-column inference on reload.

Sleep is the longest valid session per wake date in Indianapolis time, minus
recorded interruptions. Missing or incomplete values remain blank. The chart
shows dates with no data. Missing exercise durations remain blank; an exercise
with any incomplete duration in the selected dates has no displayed total.

After changing `queries.daily_wellness_factors`, regenerate the SQL snapshot and
Power BI import definition, reopen the PBIP, then refresh:

```powershell
python powerbi/sync_daily_totals.py
```

Generated SQL: `sql/Daily_wellness_chart.sql` and `sql/Daily_exercise_chart.sql`.
The script also regenerates both imports and the shared date table. The model
embeds the SQL so a checkout needs no absolute path to a local SQL file.

Calorie estimation reference:
[USDA Food and Nutrition Information Center](https://www.nal.usda.gov/programs/fnic).

Project format reference:
[Microsoft Power BI Desktop projects](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview).
