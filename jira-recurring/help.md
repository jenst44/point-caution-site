# Recurring Issues for Jira Cloud: help

## Repeat an issue
1. Open the issue you want repeated. It is the template: each copy takes its summary, description, type, priority, labels and components.
2. In the details panel, find **Repeat** (it may be collapsed).
3. Pick **Repeat**: every day, every weekday, weekly (choose the days, and every 1-4 weeks), monthly (choose the day, and every 1, 2, 4 or 6 months), every 3 months, or every year.
4. Pick **Starting** and **At**. **Next copies** shows the next three runs before you save.
5. Choose the options:
   - **Assignee**: same as the template, unassigned, or you.
   - **Due date**: none, or 0-30 days after each run.
   - **Add the date to the summary**: "Check backups (2026-12-14)", so copies are easy to tell apart.
   - **Link each copy to this issue** (a "relates to" link).
   - **Skip a run while the last copy is still open**: no pile-up when last week's copy isn't done.
   - **Ends**: never, after a number of copies, or on a date (the last run is on or before it).
6. **Save schedule**.

Copies are made within five minutes of each run time. You are the reporter of each copy where Jira allows it.

## Make one now
**Make one now** creates a copy straight away, without moving the schedule: handy to check what a copy looks like, or when something comes up early. It counts toward "after a number of copies".

## Times and time zones
Schedules use the time zone of the person who makes them, shown under the form. A schedule stays at the same local time across daylight saving changes. "Last day" means the 28th, 29th, 30th or 31st, whichever ends the month.

If Jira or the app was unavailable for a while, the missed runs make one copy, not a burst.

## Recurring issues page
**Apps → Recurring issues** lists every schedule you made across projects. **Pause** stops a schedule; **Resume** starts again from the next run (missed runs are not made up). **Remove** deletes the schedule; copies already made stay. Ended schedules stay listed until you remove them.

Anyone who can see the template issue sees its schedules; only the person who made one can change it.

## Find issues in JQL
- `recurringCount > 0`: issues that repeat
- `recurringNext <= endOfWeek()`: issues with a copy due this week

## Permissions
The app creates copies as itself. Jira gives apps project access through the **atlassian-addons-project-access** role; if a project's permission scheme removes "Create issues" from that role, schedules there stop with an error you can see on the issue.

## Limits
5 schedules per issue; 300 per person.

## If something goes wrong
- **Schedule stopped:** the template was deleted, the app lost access, or creating failed five times in a row. The reason shows on the schedule; fix it and press **Resume**.
- **A field is missing on the copy:** if Jira refuses a field for a project's screens (for example reporter or due date), the copy is made without it.
- **Subscription lapsed:** existing schedules keep running; new ones can't be made until it's active again.

Support: https://pointcaution.atlassian.net/servicedesk/customer/portal/1
