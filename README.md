# DevFest Tag Generator

A .NET console app that makes DevFest name tags from a CSV file. We used it before [DevFest Badge](https://devfestbadge.web.app/), which now does the same job in the browser.

**Use DevFest Badge instead.** This repo is kept as history.

## How it works

It reads each person's name, summary and role from the CSV file, picks the template for that role, and saves the tags to a `DevFestTags` folder on your desktop.

The CSV has no header row: `name,summary,role`. Use `~` where you want a comma in the summary. Roles are `Attendee`, `Speaker`, `Volunteer` and `Organizer`.

The names in this repo are made up. Do not commit real attendee lists.
