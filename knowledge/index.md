# Wellness knowledge index

Start here when a question depends on personal context or recorded wellness data. Follow the relevant category indexes to the individual files and reports.

| Category | What it contains | When to consult it |
| --- | --- | --- |
| [Profile](profile/index.md) | Background, routine, preferences, and short- and long-term goals | Personal context, advice preferences, and comparisons with goals |
| [Health](health/index.md) | Medical history, medications and supplements, mental wellness, and physical limitations | Health constraints or changes that could affect the interpretation of a pattern |
| [Habits](habits/index.md) | Sleep, nutrition, and exercise preferences, goals, and history | Questions about daily behavior or links between habits |
| [Database](database/index.md) | Schema, PostgreSQL access, and existing reports | Actual logged values, historical records, and report selection |
| [Analysis](analysis/index.md) | Methods for describing trends, comparing periods, and interpreting associations | Questions about changes, goal progress, or relationships between measures |
| [Wellness chat history](chats/index.md) | How to save and find private wellness transcripts | When an earlier wellness discussion or observation would help answer the question |

## Where to keep personal information

The profile, health, and habits folders contain blank templates. To start filling one in, copy it into the matching folder under `knowledge/private/`. For example, copy `knowledge/habits/sleep.md` to `knowledge/private/habits/sleep.md`. Edit the private copy. This folder stays in the Wellness Tracker workspace on OneDrive and is excluded from Git.

For each Profile, Health, or Habits index or topic, check the same relative path under `knowledge/private/` first. For example, use `knowledge/private/health/index.md` when it exists and `knowledge/health/index.md` otherwise. Apply this rule to each file, so a partially filled private folder works too. The public indexes and templates provide navigation and guidance on what to record. Treat blank fields, placeholders, and missing private facts as missing context.

To add a topic, create a blank template in its category, link it from that category's index, and use the same relative path for the private copy.

Use `knowledge/private/progress.md` to track which templates are ready, which are still being filled in, and which personal sources you want to connect later. For reviewed summaries from other AI tools, find the private Markdown file listed under **Sources to connect**.
