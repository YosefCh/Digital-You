# Existing reports

The names below are defined in [queries.py](../../queries.py). Report strings have no arguments and generally read all available history. The two functions accept a date and return SQL to pass to [`run_select`](access.md). See the [existing query guide](../../QUERY_GUIDE.md) for report definitions and the [Power BI guide](../../powerbi/README.md) for the dashboard's use of the daily totals.

See [report verification](#use-and-verification) and [known issues with food totals](#known-issues-with-food-totals).

| Name | Purpose |
| --- | --- |
| `daily_wellness_factors` | One row for each date with food, exercise, activity, stress, or valid sleep data. Includes nutrient totals, minutes, stress scores, and missing-data counts. |
| `sleep_history` | Completed sleep sessions, including naps, with interruptions subtracted. Displays the logged date, session times, and notes. |
| `full_day_summary(log_date)` | Lists the day's food, exercise, activity, and stress, plus sleep ending on that wake date and the next. Accepts an ISO date string or a date object. See [known food-total issues](#known-issues-with-food-totals). |
| `weekly_exercise` | Recorded exercise minutes and duration coverage by week and exercise type. |
| `weekly_water` | Weekly water totals and daily averages for logged days. |
| `all_food_data` | Food log detail with serving and calorie information. See [known food-total issues](#known-issues-with-food-totals). |
| `food_one_day(date)` | Meal-level nutrient totals for a date. Supply a validated ISO date. See [known food-total issues](#known-issues-with-food-totals). |
| `total_calories_by_day` | Daily calorie totals. See [known food-total issues](#known-issues-with-food-totals). |
| `stress_trends` | Daily stress labels and trailing seven-calendar-day averages by source. |
| `weekly_stress_summary` | Stress scores, high-stress counts, and scoring coverage by week and source. |
| `weekly_activity_breakdown` | Weekly recorded activity minutes, shares, and coverage by activity. |
| `activity_stress_comparison` | Stress on the same or following day for dates with and without a particular activity logged. |
| `sleep_stress_productivity` | Compares recorded stress and productivity across sleep duration bands. |
| `stress_productivity_patterns` | Distribution of productivity labels within each recorded work stress level. |
| `wellness_correlations` | Same-date associations across food, exercise, activity, sleep, and stress. |
| `next_day_correlations` | Associations with sleep or stress on the exact next calendar date. |
| `activity_wellness_correlations` | Same-date and next-day associations for named activities. |
| `food_exercise_recovery` | Compares outcomes across groups defined by recorded calories and exercise minutes, using the median of each measure as its split. |

## Use and verification

- `daily_wellness_factors` is the starting report for daily nutrition, exercise, activity, stress, and overnight sleep trends. It uses the longest valid sleep session by time in bed per Indianapolis wake date and subtracts recorded interruptions. For a requested period, select the relevant dates before computing trends or associations.
- `daily_wellness_factors` omits free-text notes. `full_day_summary(log_date)` includes notes in the `details` for the records it returns. Read the relevant source tables directly for a date range, stress entries with notes alone, or sleep sessions omitted from the summary. See [notes in the logs](schema.md#notes-in-the-logs).
- All 18 public reports ran with synthetic records through `run_select` in a read-only PostgreSQL session. Selected checks covered repeated combo ingredients, missing measurements, sleep wake dates, and same-day and next-day matching. These checks cover the tested scenarios.
- The association reports are exploratory. Check paired-day counts, alignment, and what was measured before interpreting an estimate. For a recent period, compute from the selected daily records because the existing correlation reports take no date-range argument.

Possible later additions include a date-range helper for the existing daily metrics and a structured way to record energy if the user wants to compare it with food intake.

## Known issues with food totals

For food totals, use `daily_wellness_factors` as the starting point and check `unresolved_food_entries`. The fixture audit reproduced overcounting in `all_food_data`, `food_one_day`, `total_calories_by_day`, and the food section of `full_day_summary`. It also reproduced a partial food subtotal in `full_day_summary` when a recipe was missing. Treat those totals as unreliable until the food calculations are reviewed.
