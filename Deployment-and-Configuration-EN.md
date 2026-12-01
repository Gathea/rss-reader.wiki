# Deployment & Configuration (EN)

## 1. Local Development

Serve the project directory with any static HTTP server:

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Open `http://localhost:8080`. Both `localStorage` and Service Workers work on `localhost`.

## 2. GitHub Pages

1. Go to **Settings → Pages** in your GitHub repository.
2. Select the `main` branch and `/ (root)` folder, then save.
3. GitHub Pages automatically serves the app over **HTTPS**, enabling full PWA installation and offline support.

## 3. Apache Hosting (`.htaccess.txt` & `robots.txt`)

If you host RSS Reader on a private Apache server:
- **`robots.txt`** is included to disallow search engine crawling (`Disallow: /`).
- **`.htaccess.txt`** contains an optional template with:
  - `X-Robots-Tag "noindex, nofollow"` header.
  - `mod_rewrite` rules for canonical HTTPS + `www` redirection (update `www.gaillard-thierry.fr` to your own domain before renaming `.htaccess.txt` to `.htaccess`).
