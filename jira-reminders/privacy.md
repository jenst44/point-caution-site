# Privacy policy: Issue Reminders for Jira Cloud

_Last updated: 13 December 2026. Publisher: Point Caution._

**Short version: reminders are stored in your Atlassian site's app storage and sent by Jira's own email. Nothing leaves Atlassian.**

## What the app stores
- **Reminders you create:** the issue, the note you type, the time, time zone and repeat, who it goes to (Jira account IDs and display names of named people), and delivery status. Stored in Forge storage, which Atlassian hosts for your site.
- **Your clock preference** (12 or 24-hour), keyed to your Jira account ID.
- **A search value on the issue** (`reminderDate`, `reminderCount`) so JQL can find issues with reminders. It holds only the next reminder time and a count, never the note.

## How reminders are sent
Jira sends the email through its own notification service (the issue `notify` API). The app never sees or stores email addresses. Jira only sends to people who can see the issue.

## Who can see a reminder
The person who created it, and the people it is addressed to by name. Others on the issue don't see it in the panel.

## What the app does not do
- No external services: the app has no network access outside Atlassian. Atlassian lists it as eligible for its **Runs on Atlassian** program, which requires exactly this.
- No accounts, cookies, tracking, analytics or advertising.
- No sale or sharing of data with anyone.

## Atlassian
The app runs on Atlassian Forge. Atlassian hosts it and processes data under its own policies: https://www.atlassian.com/legal/privacy-policy

## Deleting data
Remove a reminder in the issue panel or on My reminders. Uninstalling the app deletes its storage, following Atlassian's Forge data retention rules.

## Contact
Questions or requests: pointcaution@proton.me. We reply within two business days.
