# Privacy policy: Recurring Issues for Jira Cloud

_Last updated: 13 December 2026. Publisher: Point Caution._

**Short version: schedules are stored in your Atlassian site's app storage, and copies are made by Jira's own API. Nothing leaves Atlassian.**

## What the app stores
- **Schedules you make:** the template issue, the repeat rule, time and time zone, the options you chose, your Jira account ID and display name, and run history (the last copy's key, counts, the last error). Stored in Forge storage, which Atlassian hosts for your site.
- **Your clock preference** (12 or 24-hour), keyed to your Jira account ID.
- **A search value on the template issue** (`recurringNext`, `recurringCount`) so JQL can find repeating issues. It holds only the next run time and a count.

The app does not copy issue content into its storage: it reads the template from Jira at each run and creates the copy in Jira.

## Who can see a schedule
Anyone who can see the template issue sees its schedules and who made them. Only the person who made a schedule can change it.

## Account changes
Once a day the app checks the stored account IDs with Atlassian's personal data reporting API. Schedules made by closed accounts are deleted; renamed accounts get their stored display name updated.

## What the app does not do
- No external services: the app has no network access outside Atlassian. Atlassian lists it as eligible for its **Runs on Atlassian** program, which requires exactly this.
- No email addresses, accounts, cookies, tracking, analytics or advertising.
- No sale or sharing of data with anyone.

## Atlassian
The app runs on Atlassian Forge. Atlassian hosts it and processes data under its own policies: https://www.atlassian.com/legal/privacy-policy

## Deleting data
Remove a schedule in the issue panel or on the Recurring issues page. Uninstalling the app deletes its storage, following Atlassian's Forge data retention rules.

## Contact
Questions or requests: https://pointcaution.atlassian.net/servicedesk/customer/portal/1 or pointcaution@proton.me. We reply within two business days.
