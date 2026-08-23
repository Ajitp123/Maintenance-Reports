# Maintenance Reports

Year-wise maintenance payment tracker with PDF export, password-protected delete, backup & restore.

## Features

- Title: **Maintenance Reports**
- Per-year pages (JAN–DEC only)
- Serial numbers **1–12** every year
- Month column locked
- Calendar date picker
- Export to PDF (selected year)
- Password on delete + Set Password option
- **Backup** (download JSON) & **Restore** (upload JSON)
- Works offline after first load (CDN for PDF only)

## How to run locally

1. Open `index.html` in Chrome / Edge / Firefox  
2. Or use any static server: `npx serve .`

## Deploy on GitHub Pages

1. Create a new GitHub repository (e.g. `maintenance-reports`)
2. Upload all files from this folder to the repo root
3. Go to **Settings → Pages**
4. Source: **Deploy from a branch** → `main` / `root`
5. Save — site will be live at:  
   `https://YOUR_USERNAME.github.io/maintenance-reports/`

### Quick push (Git)

```bash
git init
git add .
git commit -m "Maintenance Reports app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/maintenance-reports.git
git push -u origin main
```

## Files included

| File | Purpose |
|------|---------|
| `index.html` | Main app |
| `manifest.json` | PWA / install metadata |
| `favicon.ico` | Browser tab icon |
| `icon-*.png` | App icons (72–512px) |
| `README.md` | This file |

## Default password

Delete password default: **`1234`**  
Change via **Set Password** button inside the app.

## Backup & Restore

- **Backup** → downloads a `.json` file of all years’ data  
- **Restore** → upload that JSON to recover data on another device/browser  

Password is **not** stored in backup (security).

## License

Free to use and modify.
