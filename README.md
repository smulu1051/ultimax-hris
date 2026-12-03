# ULTIMAX HRIS — Progressive Web App (PWA)

Enterprise Human Resource & Workforce Management System converted into an installable mobile app.

## What's included

| File / Folder     | Purpose                                      |
|-------------------|----------------------------------------------|
| `index.html`      | Full HRIS application + Install App button   |
| `manifest.json`   | Web App Manifest (name, icons, theme)        |
| `sw.js`           | Service Worker (offline support + install)   |
| `icons/`          | App icons (192px & 512px SVG)                |
| `README.md`       | This file                                    |

---

## How to put it online (GitHub Pages – Recommended)

1. Create a new **Public** repository on GitHub (e.g. `ultimax-hris`).
2. Upload **all** files from this folder into the repository.
3. Go to **Settings → Pages**.
4. Under **Source**, choose:
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**.
6. Wait 1–2 minutes. Your app will be live at:

```
https://YOUR-USERNAME.github.io/ultimax-hris/
```

---

## How to Install the App

### On Android (Chrome / Edge / Samsung Internet)

1. Open the GitHub Pages link on your phone.
2. You will see a blue **📲 Install App** button in the top bar.
3. Tap **Install App** → confirm.
4. The app will be added to your home screen and open in full-screen mode.

**Alternative:** Browser menu (⋮) → **Install app** or **Add to Home screen**.

### On iPhone / iPad (Safari only)

1. Open the link in **Safari**.
2. Tap the blue **📲 Install App** button in the top bar  
   *(it will show you the steps)*  
   **or** manually:
   - Tap the **Share** button (□ with ↑)
   - Scroll and tap **Add to Home Screen**
   - Tap **Add**

The app icon will appear on your Home Screen and open without Safari bars.

---

## Local testing (before uploading)

```bash
cd ultimax-hris-pwa
python3 -m http.server 8080
```

Then open `http://YOUR-COMPUTER-IP:8080` on your phone (same Wi-Fi).

---

## Notes

- All data is still stored in the browser’s **localStorage** (same as the original version).
- The app works offline for the interface after the first visit.
- Admin password is still `admin123` (change it in the code if needed).
- The **Install App** button automatically hides once the app is installed.
- For better icons later, you can replace the SVG files in the `icons/` folder with PNG versions (192×192 and 512×512).

---

## Changing app name or theme

Edit `manifest.json`:
- `name` / `short_name`
- `theme_color` / `background_color`

Then clear the site data in the browser or bump the cache name inside `sw.js` so users receive the update.
