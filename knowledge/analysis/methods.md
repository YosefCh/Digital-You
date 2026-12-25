# Analyzing wellness data

## Examples of choosing sources

Use the [knowledge index](../index.md#choose-sources-across-categories) to find the sources in these examples.

Read relevant [log notes](../database/schema.md#notes-in-the-logs) alongside measurements and ratings. Read the daily stress notes when looking for triggers, changes in routine, or what helped. Treat what the user wrote as a personal observation. If a report repeats one note across several stress ratings or across the ingredients of one meal combo, count the note once.

| Question | Sources to use |
| --- | --- |
| What did I log for lunch yesterday? | Query `food_log` and `food` for the date and meal. Include relevant meal notes when they clarify the entry. |
| I felt overwhelmed again this week. What seemed to help last time? | Use the profile background and usual routine to understand what was going on and which strategies would fit now. Read the mental-wellness notes and use the [wellness chat index](../chats/index.md), if available, to find the earlier discussion. Check recorded stress by source, overnight sleep by wake date, and relevant stress, sleep, or activity notes for this week and for the earlier episode if dates are known. |
| Could a change in my routine be related to higher stress? | Use the profile background and lifestyle-and-routine file to identify the usual schedule, when it changed, and any other changes in responsibilities. Compare stress ratings and daily stress notes before and after that date. Check related activity, exercise, or sleep records and compare logging coverage across periods. |
| I keep feeling worse after family visits. What might be connected? | Use mental-wellness observations, relevant family circumstances in the profile, and matching chats. Compare recorded family stress and sleep around dated visits when dates are available. Consider family medical history when a specific symptom or known condition makes it relevant. |
| My sleep has changed. What should I look at? | Use the profile background and routine to check for schedule changes or new demands, and read the sleep habits file for the usual pattern. Compare recorded sleep by wake date with the timing of routine, medication, or supplement changes. Check sleep notes and stress ratings around the same dates. Treat a shared change in timing as a hypothesis and explain what could help distinguish it from other explanations. |
| What should I focus on this month? | Read the goals and lifestyle files and compare current goals with the relevant logs. Check habits, preferences, and health limitations that could affect what is realistic. Explain which goal or feasible routine change you would prioritize and why. |

## Define the comparison

- Identify the measures, units, and dates the user is asking about. Spell out the date range for relative periods such as last month. Apply the same definition and time basis across periods.
- Use repeated observations across comparable periods. Compare changes with ordinary fluctuations and describe a finding as statistically meaningful only when the data and analysis support it.
- Choose the unit of analysis that matches the question. Use sessions for questions about naps or individual workouts and dates for questions about day-to-day habits. For overnight sleep trends, use the local wake date and state which sessions are included.
- For goal progress, read the target, unit, and effective dates from the relevant profile or habit file. Report how many eligible observations met the target and how much of the period has usable records. Say when the target or the completeness of the records is unknown.

## Check coverage

- Count eligible days, days with usable data, and missing or incomplete days. Preserve the difference between an explicitly logged zero and a day with no record. A food day with entries can still be missing meals, and an unlogged exercise day leaves activity unknown.
- Use complete pairs for correlations and report their count and dates. Short samples, uneven logging, extreme days, and overlapping goals or habits can affect the estimates.
- Interpret stress scores as summaries of ordered labels. Keep `No Work` and unknown ratings out of score averages. A recorded zero represents the lowest stress label.

## Interpret timing and patterns

- Align a day's stress or exercise with the following wake date when asking how the day relates to the subsequent night. Same-date sleep may precede that day's food or activity. Match the exact next calendar date and leave gaps when no matching measurement exists.
- Describe the direction and size of an association, then consider other explanations such as changes in health, schedule, treatment, or logging. Correlation alone cannot establish cause. Present possible causes as hypotheses.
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

State which information is missing, which results are provisional, and how those gaps affect the conclusion. When useful, suggest an additional measurement or question that could resolve an uncertainty.

## Response footer

End every response with **Basis**, followed by the sources and steps that shaped the answer. Use one short line for simple replies and a few lines when the analysis has more than one source or step.

- **Knowledge** · Give the exact repository-relative path of each file consulted and which category it came from. State what it supplied, such as a goal, health context, or report instructions. For private files, use the filename and its role in the answer.
- **Database** · Name the query or report actually run and give the date range and important filters. For custom SQL, name the relevant tables and what was selected. Include counts or missing records when they affect the result. If you consulted database documentation without running a query, say that in the footer.
- **Other sources** · Identify any notebook, project file, external source, or conversation detail that materially informed the answer.
- **Method** · Give enough detail to reproduce the result when applicable. Include the comparison, calculation or selection rule, and the assumption or data gap that changed the answer.

For a conversation-only reply, use **Basis** · Conversation only.

Example format for a sleep trend using both personal context and recorded data.

> **Basis** · Knowledge [file path and category] for [relevant context]. Database [report], [start date] to [end date]. Method [comparison and how gaps were handled], using [coverage count].
