# User Guide (EN)

## 1. Adding RSS / Atom Feeds

Click **Add Feed** (`Ajouter un flux`) in the top bar:
1. Enter the RSS or Atom feed URL (e.g., `https://www.lemonde.fr/rss/une.xml`).
2. Optionally set a custom title.
3. Choose an existing folder/category or create a new one.

On first launch, three default feeds are pre-loaded (`Le Monde`, `Korben`, `Science & Vie`).

## 2. Automatic RSS Scanner

Click **Find RSS Feed** (`Trouver un flux RSS`) to discover feeds from any website:
1. Enter a domain or URL (e.g., `www.futura-sciences.com`).
2. The scanner fetches the page HTML via public CORS proxies (`api.allorigins.win`, then `api.codetabs.com`) and looks for `<link type="application/rss+xml">` or `atom+xml` tags.
3. If none are found in the HTML, it probes common feed paths (`/feed`, `/rss`, `/rss.xml`, `/atom.xml`).
4. Customize the title and destination folder, then click **Add this feed**.

## 3. Google News Explorer

Click **Explore Google News** (`Explorer Google Actualité`):
1. Enter any keyword or topic (e.g., `Gardening`, `AI`, `Cinema`).
2. The app builds a dynamic Google News RSS URL (`https://news.google.com/rss/search?q=...&hl=fr&gl=FR&ceid=FR:fr`) and verifies it.
3. Click **+ Add** to subscribe to it under the `Actualités` folder.

## 4. Folders, Read Status & Favorites

- **Folders**: Rename any folder from the sidebar. Feeds without a category default to `Général`.
- **Read / Unread**: Opening an article marks it as read automatically. You can also toggle read status manually or click **Mark all as read** (`Marquer tout lu`) for the currently filtered view.
- **Favorites**: Click the star/favorite icon on any article card to save it to the **Favorites** view.

## 5. Backup & Restore (JSON)

In the sidebar under **Backup** (`Sauvegarde`):
- **Export** (`Exporter`): Downloads a `rss_backup_YYYY-MM-DD.json` file containing your feeds, favorites, and read article URLs.
- **Import** (`Importer`): Restores feeds, favorites, and read history from a previously exported `.json` file.

## 6. Installing as a PWA

When served over HTTPS (or `localhost`), compatible browsers display an **Install App** banner at the bottom of the screen, allowing you to install RSS Reader as a standalone desktop or mobile app.
