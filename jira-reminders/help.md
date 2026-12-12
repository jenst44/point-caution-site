# Issue Reminders for Jira Cloud: help

## Set a reminder
1. Open an issue. In the details panel, find **Reminders** (it may be collapsed).
2. Type a note (optional): it goes in the email.
3. Pick **When**: In 1 hour, Tomorrow 9:00, Monday 9:00, or any date and time.
4. Pick **Repeat**: once, daily, every weekday, weekly or monthly.
5. Pick **Who gets it**: you, the assignee, reporter, watchers, and up to 10 named people.
6. **Save reminder**.

Jira emails each recipient within five minutes of the time, with a link to the issue. Recipients need nothing installed or set up, but must be able to see the issue.

## Times and time zones
Reminders use the time zone of the person who sets them, shown under the form. A repeating reminder stays at the same local time across daylight saving changes. Tick or untick **12-hour clock** to choose how times show; until you do, it follows your browser's language.

## My reminders
**Apps → My reminders** lists every upcoming reminder you created or receive, plus recently sent ones. Open the issue, **Remind again tomorrow**, or **Remove** your own.

## Find issues in JQL
- `reminderDate <= endOfWeek()`: issues with a reminder due this week
- `reminderCount > 0`: issues with any upcoming reminder

## Limits
Notes up to 500 characters; 25 reminders per issue; 500 per person; 10 named people per reminder.

## If something goes wrong
- **No email:** check spam and Jira's notification settings. A reminder whose issue was deleted, or that fails five times, shows as failed on My reminders.
- **Subscription lapsed:** existing reminders keep going out; creating new ones is paused until the subscription is active again.

Support: pointcaution@proton.me
