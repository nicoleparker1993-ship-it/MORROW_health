# Morrow

**Your journey. Your pace.**

Morrow is an installable, mobile-first Progressive Web App for personal wellbeing tracking. This starter build includes local IndexedDB storage and an offline service worker.

## Run locally

Use a local web server (do not open `index.html` directly, because service workers and IndexedDB work best on an HTTP origin).

For example:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Publish with GitHub Pages

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository root (so `index.html` is at the top level).
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select your main branch and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.
7. Open the published HTTPS address in Safari on your iPhone.
8. Tap **Share → Add to Home Screen**.

If you publish under a project subfolder, the relative asset paths in this project are designed to work from that folder.

## Included in this build

- Home, My Plan, My Progress and Profile
- Food logging with calories and macros
- Water logging and a filling bottle visual
- Movement logging and weekly totals
- Medication list and Taken / Skipped logs
- Weight and body measurement entries
- Recipes and shopping lists
- Weekly and monthly date selection
- Local IndexedDB persistence
- Offline app shell
- Editable profile units and daily goals
- Morrow heart mark and responsive styling

## Current limitations

This is an integrated personal-tracking app build, not a fully validated production release. The visual refresh gives the app a more editorial Morrow identity and a quieter, simplified home screen. The existing tracker workflows and local data model are retained. It does not yet include full edit flows for every record, full recipe-to-shopping ingredient transfer, searchable historical records, complete weekly/monthly analytics, advanced goal progress, or comprehensive migration/version testing. Some forms and history views are intentionally basic.

All data is stored in the browser on the device. There is no cloud sync, backup or export. Clearing browser/site data or losing the device can permanently remove records. Test with non-important sample data first.

## Data and privacy

No account or external backend is required. Google Fonts are loaded from the web when available; the app's core interface remains usable if the font request is unavailable.


## Updating an existing repository

Upload and commit the contents of this ZIP to the repository root, replacing the matching existing files and folders. Keep `index.html`, `manifest.webmanifest`, `service-worker.js`, `src/`, and `icons/` at the root level. The service-worker cache is versioned `morrow-v2` so the browser can pick up the refreshed assets after deployment. Existing IndexedDB data uses the same database name and schema and is not intentionally cleared by this visual update.
