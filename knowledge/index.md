# Wellness knowledge index

Start here when a question depends on personal context or recorded wellness data.

| Category | What it contains | How it can inform an answer |
| --- | --- | --- |
| [Profile](profile/index.md) | Background, routine, preferences, and short- and long-term goals | Personal context, advice preferences, and comparisons with goals |
| [Health](health/index.md) | Medical history, medications and supplements, mental wellness, and physical limitations | Health constraints or changes that could affect the interpretation of a pattern |
| [Habits](habits/index.md) | Sleep, nutrition, and exercise preferences, goals, and history | Questions about daily behavior or links between habits |
| [Database](database/index.md) | Schema, PostgreSQL access, and existing reports | Actual logged values, historical records, and report selection |
| [Analysis](analysis/index.md) | Methods for describing trends, comparing periods, and interpreting associations | Questions about changes, goal progress, or relationships between measures |
| [Wellness chat history](chats/index.md) | How to save and find private wellness transcripts | When an earlier wellness discussion or observation would help answer the question |

## Choose sources across categories

Use the [Profile index](profile/index.md) for the initial Profile review. Read background, lifestyle and routine, preferences, goals, and any additional filled-in topics listed there. Use the [file lookup guidance](#find-personal-files) for the personal copies. Reopen a Profile file when you need specifics, circumstances may have changed, or earlier context is no longer available.

Skim the Health and Habits indexes for context that could affect the answer. Follow clues across categories, including relevant records and past chats. Check a report's date coverage and limitations before using its results. See the [source-selection examples](analysis/methods.md#examples-of-choosing-sources).

If a summary from another AI tool could help, look for its Markdown file under **Sources to connect** in `knowledge/private/progress.md`, if that file exists. Use the summary as background.

## Find personal files

For each index or topic file, check the same relative path under `knowledge/private/` first. For example, look for `knowledge/private/profile/background.md` even when the link points to `knowledge/profile/background.md`. Use the corresponding file under `knowledge/` if the private copy is missing. Blank template fields count as missing information. This works for partially filled private folders and clones that keep their files directly under `knowledge/`.

The shared `knowledge/` directory contains the repository templates. Git ignores `knowledge/private/`, where personal files in this workspace are kept.
