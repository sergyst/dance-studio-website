# Ember & Barre — Dance Studio Website

A two-language (Hebrew + English) landing page for a dance studio, with an
inquiry form that saves trial-class requests to a Google Sheet and emails
you the moment someone submits.

## Structure

```
dance-studio-website/
├── index.html         # Hebrew version (root — the primary site for Israel)
├── en/
│   └── index.html     # English version
└── README.md
```

Each page links to the other via the small "EN" / "עברית" toggle in the nav.
Everything is a single self-contained HTML file — no build step, no
dependencies to install.

## Before you go live, fill in the placeholders

Both files use example values in a few places — search each file for these
and replace them:

- `[Add your studio address]`, `[Add your phone number]`, `[Add your studio email]`
  in the "Visit us" section
- `studio@example.com` in the form's email fallback (appears twice: in the
  `mailto:` link and in the JS `sendByEmail` function)
- `PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE` — see below

## Connecting the form to a Google Sheet

The form is wired to save inquiries three ways, in order:
1. Claude's artifact storage (only works while previewing inside Claude — ignore this one once deployed)
2. **Your Google Apps Script Web App** — this is the one that matters once live
3. A `mailto:` link as a last-resort fallback

To wire up #2:

1. Create a Google Sheet with a header row:
   `Timestamp | Name | Email | Phone | Class | Preferred Time | Message`
2. In the Sheet, go to **Extensions → Apps Script** and paste:

   ```javascript
   function doPost(e) {
     const data = e.parameter;

     // Honeypot: real visitors never fill this hidden field. If it's filled, drop silently.
     if (data.website && data.website.trim() !== '') {
       return ContentService.createTextOutput(JSON.stringify({ status: 'ok' }))
         .setMimeType(ContentService.MimeType.JSON);
     }

     const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
     sheet.appendRow([
       new Date(),
       data.name || '',
       data.email || '',
       data.phone || '',
       data.classInterest || '',
       data.preferredTime || '',
       data.message || ''
     ]);

     MailApp.sendEmail({
       to: 'studio@example.com', // ← replace with your real inbox
       subject: 'New trial class inquiry — ' + (data.name || 'unknown'),
       body:
         'Name: ' + (data.name || '') + '\n' +
         'Email: ' + (data.email || '') + '\n' +
         'Phone: ' + (data.phone || '') + '\n' +
         'Class: ' + (data.classInterest || '') + '\n' +
         'Preferred time: ' + (data.preferredTime || '') + '\n' +
         'Message: ' + (data.message || '')
     });

     return ContentService.createTextOutput(JSON.stringify({ status: 'ok' }))
       .setMimeType(ContentService.MimeType.JSON);
   }
   ```

3. **Deploy → New deployment → Web app**. Execute as **Me**, access **Anyone**. Deploy and authorize it.
4. Copy the URL ending in `/exec`.
5. In *both* `index.html` and `en/index.html`, replace:
   ```javascript
   const APPS_SCRIPT_URL = 'PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE';
   ```
   with your real URL.

Any time you edit the Apps Script code afterward, redeploy via
**Manage deployments → edit → new version**, or the old code keeps running.

Note: because Apps Script doesn't return CORS headers the browser can read,
the form submits with `mode: 'no-cors'` and assumes success once the
request goes out without a network error. Check the Sheet directly while
testing to confirm rows are actually landing.

## Deploying on GitHub Pages

1. Create a new repository on GitHub (public, so Pages can serve it for free).
2. From this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git branch -M main
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source → Deploy from a branch → `main` / `/ (root)`**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`
   within a minute or two. The Hebrew homepage and the `en/` English page
   will both work since all internal links are relative.
5. Optional: add a `CNAME` file with your custom domain if you have one, and
   point its DNS at GitHub Pages.

## Notes

- All photography is hotlinked from Pexels (free, no attribution required)
  — nothing to host locally.
- Fonts load from Google Fonts via `<link>` tags — also nothing to bundle.
- The small "Studio owner? View inquiries" link in the footer only works
  while the page is open inside Claude (it reads Claude's artifact
  storage). It's harmless to leave in, but it won't show anything once
  deployed — your real inquiries live in the Google Sheet instead.
