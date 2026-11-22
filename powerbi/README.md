# Wellness Tracker Power BI project

Open `Wellness Tracker.pbip` in Power BI Desktop. Keep the PBIP file and its
`Wellness Tracker.Report` and `Wellness Tracker.SemanticModel` folders together.

The PostgreSQL source is `localhost:5432`, database `LIVE_wellness_tracker`.
Use Database authentication and the credentials from the project's local
`config.json`. Power BI stores credentials locally; no password is saved here.

Power BI data caches and machine-specific local settings are excluded from Git.
On a new checkout, use **Home > Refresh** to load the data from PostgreSQL.

Project format reference:
[Microsoft Power BI Desktop projects](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview).
