# Audit Log Archive for Confluence: help

Confluence Cloud keeps its product audit log for up to 12 months. Audit Log Archive copies every record into Forge storage on your own Confluence site, so you can answer "who changed this, and when?" long after Jira has dropped the record.

## Getting started

1. Install the app. Only Confluence administrators can open it: **Confluence settings > Audit Log Archive** (in the sidebar under Apps or Integrations).
2. Nothing to configure. Within an hour the first copy runs and takes every record Confluence still has; after that, new records are copied every hour.
3. Choose **Keep records for**: 1, 2, 3, 5 or 7 years, or forever (default 3 years). Older records are deleted once a day.

The status line shows whether archiving is healthy, when it last checked, how many records are archived and the oldest one.

## Searching

- **From / To**: dates (UTC days).
- **Category**: Confluence's audit categories, such as Permissions, Users and groups, Space configuration, Global configuration, Apps.
- **Changed by**: a person, an app or automation, or the system. Confluence records many changes made by apps or the system without an author; those show as "System".
- **Contains**: any text in the summary, object, changes, related items or IP address.

Results are newest first, 100 at a time; select **Show more** for the next 100. Names are looked up when you search (as you, the signed-in admin) and are never stored.

## Exporting

**Export CSV** exports everything matching the current filters (up to 100,000 records per export; narrow the dates for more). Columns: created (UTC), category, summary, actor type, author account ID, author name, object, changes, related items, IP address, record ID. Cells that a spreadsheet would treat as formulas are prefixed with an apostrophe.

## Good to know

- The archive starts with whatever Confluence still has when you install it. Records Confluence deleted before that can't be recovered by any app.
- If the subscription lapses, archiving keeps running so your evidence has no gaps; searching and exporting need an active subscription.
- Export what you need before uninstalling: Atlassian keeps an app's Forge storage for 28 days after uninstall and then deletes it, and reinstalling starts a new, empty archive.
- Confluence's audit log covers administration and permissions (spaces, users and groups, global settings, apps). It doesn't record every page edit; those are in each page's history.

## Support

[Point Caution support portal](https://pointcaution.atlassian.net/servicedesk/customer/portal/1) · pointcaution@proton.me
