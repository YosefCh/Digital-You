# PostgreSQL schema

[Create_tables.sql](../../sql/Create_tables.sql) defines the tables. Use the SQL for exact column names, constraints, and data types.

| Tables or view | What a record represents |
| --- | --- |
| `food` and `food_log` | Food definitions with nutrients per serving, and logged quantities by date and meal label. A combo log can contain multiple ingredient rows. |
| `all_combos` | A view combining the ingredients and serving sizes from individual combo views. `WellnessTracker.create_combo_view(combo_name, food_names, food_servings)` and `rebuild_all_combos_view()` maintain these views. A freshly initialized database may lack this view. |
| `exercise` and `exercise_log` | Exercise types and names, and logged instances with optional minutes. |
| `activity` and `activity_log` | Named activities and logged instances with optional minutes. |
| `stress_log` | One row per logged day, with work, family, health, and other stress labels and a work productivity label. |
| `sleep_log` | Sleep sessions with bedtime, wake time, and interruptions when available. A date can have more than one session. |
| `water_log` | A running daily total in ounces on logged days. |
| `weather_log` and `hygiene_log` | Daily weather observations and recorded hygiene entries. |
| `body_measurements` | Logged weight in pounds, waist in inches, or both. |

Food calculations use the current food and recipe definitions. Changes to those definitions can change historical totals. Meal labels describe meal categories and the schema has no meal timestamps. [Combo view implementation](../../wellness_tracker.py#L498)

## Notes in the logs

`food_log`, `exercise_log`, `activity_log`, `stress_log`, `sleep_log`, `weather_log`, and `hygiene_log` have an optional text column named `notes`. These notes can record circumstances, symptoms, routines, or observations that help explain the logged values. For example, the schema has no dedicated energy rating, but dated notes about energy may be available.
