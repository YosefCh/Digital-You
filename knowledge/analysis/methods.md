# Analyzing wellness data

## Define the comparison

- Identify the measures, units, and dates the user is asking about. Spell out the date range for relative periods such as last month. Apply the same definition and time basis across periods.
- Choose the unit of analysis that matches the question. Use sessions for questions about naps or individual workouts and dates for questions about day-to-day habits. For overnight sleep trends, use the local wake date and state which sessions are included.
- For goal progress, read the target, unit, and effective dates from the private profile. Report how many eligible observations met the target and how much of the period has usable records. Say when the target or the completeness of the records is unknown.

## Check coverage

- Count eligible days, days with usable data, and missing or incomplete days. Preserve the difference between an explicitly logged zero and a day with no record. A food day with entries can still be missing meals, and an unlogged exercise day leaves activity unknown.
- Use complete pairs for correlations and report their count and dates. Short samples, uneven logging, extreme days, and overlapping goals or habits can affect the estimates.
- Interpret stress scores as summaries of ordered labels. Keep `No Work` and unknown ratings out of score averages. A recorded zero represents the lowest stress label.

## Interpret timing and patterns

- Align a day's stress or exercise with the following wake date when asking how the day relates to the subsequent night. Same-date sleep may precede that day's food or activity. Match the exact next calendar date and leave gaps when no matching measurement exists.
- Describe the direction and size of an association, then consider other explanations such as schedule changes, illness, treatment changes, day of week, season, and changes in logging. Correlation alone cannot establish cause.
- For food and energy, use dated energy observations if they exist. Explain when observations are too sparse or inconsistent for a quantitative comparison.

## Present the evidence

Identify the source, period, units, and key coverage counts. Use these labels where the distinction matters.

| Type | What to include |
| --- | --- |
| Recorded fact | A database entry or an explicitly confirmed item in the personal profile, with its source. |
| Personal observation | The user's account of what they noticed, with dates when available. |
| Statistical finding | A result calculated from the available observations, with counts and a brief explanation of the method. |
| Assumption | A choice made to interpret the question or define the comparison. |
| Hypothesis | A possible explanation described with the evidence needed to assess it. |
| Recommendation | A proposed action tied to the user's goals, preferences, and relevant constraints. |

State which information is missing, which results are provisional, and how those gaps affect the conclusion.

## Response footer

End every response with **Basis**, followed by the sources and steps that shaped the answer. Use one short line for simple replies and a few lines when the analysis has more than one source or step.

- **Knowledge** · Give the exact repository-relative path of each file consulted and which category it came from. State what it supplied, such as a goal, health context, or report instructions. For private files, use the filename and its role in the answer.
- **Database** · Name the query or report actually run and give the date range and important filters. For custom SQL, name the relevant tables and what was selected. Include counts or missing records when they affect the result. If you consulted database documentation without running a query, say that in the footer.
- **Other sources** · Identify any notebook, project file, external source, or conversation detail that materially informed the answer.
- **Method** · Give enough detail to reproduce the result when applicable. Include the comparison, calculation or selection rule, and the assumption or data gap that changed the answer.

For a conversation-only reply, use **Basis** · Conversation only.

Example format for a sleep trend using both personal context and recorded data.

> **Basis** · Knowledge [file path and category] for [relevant context]. Database [report], [start date] to [end date]. Method [comparison and how gaps were handled], using [coverage count].
