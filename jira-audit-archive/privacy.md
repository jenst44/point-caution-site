# Audit Log Archive for Jira: privacy

Last updated: 13 December 2026. Publisher: Point Caution.

**Where data lives.** The app runs on Atlassian Forge ("Runs on Atlassian"). It copies your Jira audit records into Forge storage that belongs to your Jira site. No data is sent to Point Caution or any other service, and we can't see your records.

**What is stored.** Jira audit records as Jira provides them: time, category, summary, the object changed, changed values, related items, the account ID of the person who made the change and their IP address. The app also stores, per account ID, whether it is a person or an app account, and its settings (retention period) and run status. Display names are not stored: they are looked up when an administrator searches or exports.

**Who can see it.** Only Jira administrators of your site, inside Jira.

**How long.** For the retention period your administrator chooses (1 to 7 years, or until the app is uninstalled). Records past it are deleted daily. After the app is uninstalled, Atlassian deletes its Forge storage (currently after 28 days).

**Closed accounts.** The app uses Atlassian's personal data reporting API daily. When an Atlassian account is closed, its account ID is replaced with "erased-account" throughout the archive and the IP addresses of that person's changes are removed.

**Questions.** pointcaution@proton.me
