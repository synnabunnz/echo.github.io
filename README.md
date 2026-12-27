# ECHO Alliance Member Hub — Season 5

An independently built, unofficial Last War: Survival member hub. No dependencies or build step required.

## Publish on GitHub Pages

1. Sign in to GitHub. Create a repository for ECHO, e.g. `echo-member-hub` (or `YOUR-USERNAME.github.io` for a user site).
2. Extract this ZIP and upload **all the files inside**, including `.nojekyll`, to the root of the repository's main branch.
3. Under repository Settings > Pages, choose Deploy from a branch, main, / (root), then Save.
4. Use the published URL shown by GitHub under Pages. A project site normally has the form https://YOUR-USERNAME.github.io/echo-member-hub/.
5. Open it on a phone and check the game date, theme and navigation. On supported browsers you can install it from the browser's Add to Home Screen / Install app menu.

## Update shared content securely

- Edit the file `alliance-data.js` directly or use the site's R4/R5 content editor to preview and export the updated file.
- Replace the file in your repo and commit or open a pull request. No member can change shared content unless they possess repository write permissions.
- Enable two-factor authentication on officer accounts and use trusted collaborator roles and branch protection where available. Do not add credentials to frontend files.
- The site itself does NOT authenticate the editor or pretend an in-browser password provides protection. Drafts are transient and affect only that open tab; the authoritative version is the committed file.
- GitHub Pages content can be publicly visible, including the source and roster. Keep private or sensitive plans elsewhere. The hosted ChatGPT preview is separate; updating GitHub does not update that preview.

## Before launch

In the editor, set server number, Season 5 start date, UTC reset hour (default midnight UTC is a placeholder), alliance safe time, actual dates/times, approved leadership roster, and both Desert Storm team assignments. The initial leadership roster and tactical plan are draft content, and event schedules are generic or awaiting confirmation.

Daily checklist and VS points are stored on each member's device using local storage; they are not synchronized. The site has no backend, live game data, analytics, or shared score reporting. Guides use original summaries from Last War community resources linked in the Guides page; event details may change, so verify in-game. The offline service worker requires HTTPS and prefers fresh content when connected.

## File map

- index.html — page structure
- style.css — navy/gold styling and responsive layout
- app.js — dashboard, checklists, VS, season, events, teams, guides and editor
- alliance-data.js — the shared content file officers can update
- manifest.webmanifest, service-worker.js, icon*.png — installable web app components

The functional reference was the publicly visible RZSN Member Hub. Its repository did not declare a license at the time of inspection; this project was independently implemented, without using its code or assets.
