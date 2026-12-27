# ECHO Alliance Member Hub — Season 4

Unofficial Last War: Survival member hub for server 1855. No dependencies or build step required.

## Update your existing GitHub Pages hub

Extract this complete ZIP and upload all files inside it into the existing repository root, replacing the matching files. This includes alliance-data.js with the latest default shared content; back up any custom announcements or roster changes first. Include the hidden .nojekyll file if your file manager shows it. The app hides retired event and announcement titles from older data files. If you want to remove obsolete assignment data from the repository itself, edit alliance-data.js separately; do not publish private strategy or personal information.

The member hub is a read-only reference with tappable checklists, details, day selectors, season chapters, guide topics and theme toggle. There are no text or number fields, no personal score logging, no online content editor, and no personal reset override. Checklist progress is stored only on the member's device and resets at server reset; weekly season goals reset Monday. The ECHO goal remains over 7,500,000 VS points. The configured reset is 02:00 UTC (21:00 EST, previous day). Eastern display follows daylight saving. Season 4 launch date is unset until confirmed.

## Publish on GitHub Pages

1. Upload the files to the root of your existing public repository's main branch.
2. In repository Settings > Pages, choose Deploy from a branch, main, / (root), then Save if not already configured.
3. Open the published URL shown in Pages. Refresh to receive the new service worker and confirm the new layout.

## Update shared content securely

Authorized repository writers can edit alliance-data.js directly through GitHub to update announcements, leadership, event dates and the confirmed season start date (YYYY-MM-DD). Use two-factor authentication and trusted collaborators. GitHub Pages source and published content are public, so never include credentials or private information. Updating GitHub does not update the separate ChatGPT-hosted preview.

Daily tasks and guides give concrete game menu paths and resource names. Game mechanics can change; confirm live rewards and scoring in server 1855. The site does not connect to Last War or collect shared scores.

The functional reference was the publicly visible RZSN Member Hub. This project was independently implemented without using its code or assets.
