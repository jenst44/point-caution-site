---
title: Markdown Import & Git Sync for Confluence: privacy
---

# Privacy: Markdown Import & Git Sync for Confluence

Point Caution makes this app. It runs entirely on Atlassian's platform (Forge, "Runs on Atlassian"): it has no servers of its own and sends no data outside Atlassian.

## What the app handles

- **Your Markdown and files:** read in your browser (import) or sent by your own CI to your Confluence site's address for this app (Git sync), turned into Confluence pages and attachments, and not kept by the app afterwards.
- **What it stores, in Atlassian's Forge storage for your site:** which page belongs to which file (page ids, file paths and a change fingerprint), Git sync connections (name, space and page ids, and a one-way hash of the token, never the token itself), and the last run's counts and messages.
- **Nothing personal:** the app does not store account ids, names or email addresses.

## What it doesn't do

No analytics, no tracking, no advertising, no sale or sharing of data. Point Caution cannot see your content or your stored data.

## Deletion

Disconnecting a Git sync connection deletes its stored data. Uninstalling the app deletes all of its stored data after Atlassian's retention period. Pages the app created stay in Confluence, under your control.

## Contact

pointcaution@proton.me
