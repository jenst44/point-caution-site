---
title: Markdown Import & Git Sync for Confluence: help
---

# Markdown Import & Git Sync for Confluence

Turn Markdown into real Confluence pages, once or on every Git push.

## Import files or a folder

1. In any space, open **Markdown import** in the space sidebar (under Apps).
2. **Choose a folder**, **Choose files**, drop files onto the page, or **Paste Markdown**.
3. Check the page tree and the preview. Pages with notes (for example a missing image) are marked.
4. Under **Import under**, pick the parent page (the space home by default).
5. Select **Import**. When it finishes, **Open the first page**.

Import the same files under the same parent again to **update** those pages: only changed pages get a new version.

### How files become pages

| In your files | In Confluence |
| --- | --- |
| A folder | A parent page. Its README.md or index.md is that page's content; otherwise it lists its child pages. |
| `title:` in front matter, or the first `# Heading` | The page title (else the file name: `02-deploy-guide.md` becomes "Deploy guide") |
| `labels:` or `tags:` in front matter | Page labels |
| `[text](other.md)` and `[text](other.md#heading)` | Links to the other page (and heading) |
| `![alt](images/x.png)`, `[spec](spec.pdf)` | Attachments on the page |
| Code fences with a language | Code blocks with that language |
| Tables, task lists `- [ ]`, footnotes | Tables, Confluence tasks, numbered notes |
| `> [!NOTE]`, `[!TIP]`, `[!WARNING]`… | Info, tip and warning panels |
| ` ```mermaid ` code blocks | Code blocks, or diagrams drawn by our Mermaid Diagrams & Markdown app if you tick the option (install that app first) |
| Raw HTML | Shown as text (never run) |

Page titles are unique in a Confluence space. If a title is already used by another page, the import adds the folder name, for example "Setup (Guides)", and links follow the new title.

Hidden folders (starting with a dot) and `node_modules` are skipped. Each page's images and files can be up to 2.9 MB in total.

## Edits made in Confluence are kept

If someone edits an imported or synced page in Confluence, the next import or sync does **not** overwrite it. The page is reported as "kept: edited in Confluence", and in Git sync the run log counts it and CI shows a notice. Copy the edit into the Markdown file, or replace the page:

- Import: tick **Overwrite pages that were edited in Confluence**.
- Git sync: add `--overwrite` to the command for one run.

The overwritten edit stays in the page history.

## Export pages to Markdown

Move existing Confluence docs into Git, or back them up as plain files.

1. Open **Markdown import > Export** and pick a page.
2. Select **Export as Markdown**. The page and every page below it are read, with their images and attached files.
3. Select **Download** to get a .zip. Pages with children become folders with a `README.md`; each file starts with its title in front matter, so importing it again gives the same titles.

Code blocks, tables, task lists, info/tip/note/warning panels, links between exported pages and diagrams from our Mermaid, PlantUML and LaTeX Math apps come out as Markdown. Other macros leave a `<!-- Confluence macro: name -->` marker and are listed under the notes. Up to 500 pages and 3 MB per file per export.

## Git sync (docs as code)

Keep a docs folder in GitHub, GitLab, Bitbucket or any Git host in sync with Confluence.

1. Open **Markdown import > Git sync** and select **New connection**. Name it and pick the parent page. You need permission to edit that page.
2. Copy the **URL** and the **token**. The token is shown only once.
3. Download **confluence-sync.mjs** and commit it to your repository as `.github/confluence-sync.mjs`. It needs Node.js 18 or later and nothing else.
4. Add repository secrets `CONFLUENCE_SYNC_URL` and `CONFLUENCE_SYNC_TOKEN`, and the workflow shown on the page.
5. Push. Each run sends the pages to your Confluence; unchanged pages are skipped. The result appears on the Git sync tab under **Last run**.

To draw ` ```mermaid ` blocks as diagrams (needs the Mermaid Diagrams & Markdown app), add `--mermaid` to the command.

Other CI systems: run `node confluence-sync.mjs docs` with the two variables set. Try `node confluence-sync.mjs docs --dry-run` to see the page titles without sending anything.

- **Deleted files:** pages are kept by default. Tick **Move pages to trash when their files are deleted** to trash them (restorable from the space's trash).
- **New token:** makes a new token and stops the old one at once.
- **Disconnect:** stops syncing. Pages stay.
- Pages synced from Git are created and updated by the app, so their history shows the app as the author.

The script sends files only to your Confluence site's own address for this app. Nothing passes through Point Caution or any other server.

## If something goes wrong

- **A page failed: "Another page in this space is already called…"**: give the file a different title with front matter `title:` or its first heading.
- **401 Unauthorized** in CI: the token was replaced or the connection removed. Make a new token.
- **Image not found** notes: check the image path is relative to the Markdown file and inside the folder you import.
- Importing needs an active subscription. Imported pages never depend on the app.

## Support

Email pointcaution@proton.me or use the [support portal](https://pointcaution.atlassian.net/servicedesk/customer/portal/1). We reply within 2 business days.
