# Architecture & Détails Techniques (FR)

## Vue d'ensemble

RSS Reader est une application web monopage entièrement exécutée côté client, sans étape de compilation ni dépendance serveur.

## Clés `localStorage`

| Clé | Rôle |
| :--- | :--- |
| `rss_feeds_v2` | Liste des flux abonnés (`{ url, title, category }`). |
| `rss_read_v1` | Liste des URL d'articles lus (chargée dans un `Set` en mémoire). |
| `rss_favs_v1` | Liste des articles enregistrés en favoris. |
| `rss_articles_cache_v1` | Jusqu'à 300 articles récents mis en cache pour la lecture hors-ligne. |

## Récupération des flux & Protection anti-429

- Les flux sont chargés **séquentiellement** via `https://api.rss2json.com/v1/api.json?rss_url=`.
- Les URLs sont nettoyées avant l'appel (`feed.url.replace(/([^:]\/)\/+/g, "$1")`) pour supprimer les doubles slashs accidentels.
- Une **pause de 1,5 seconde** est appliquée entre chaque flux afin d'éviter les erreurs `HTTP 429` (limite de débit). En cas de `429`, une pause supplémentaire de **3 secondes** est appliquée.
- Les articles sont triés par date décroissante (`pubDate`) puis mis en cache.

## Service Worker (`sw.js`) & PWA

- **Manifest & Favicon dynamiques** : `script.js` génère dynamiquement un `Blob` pour le manifeste PWA (`display: "standalone"`) ainsi qu'une icône SVG au chargement.
- **Cache applicatif (`rss-reader-v3`)** : Met en cache `./`, `./index.html`, `./style.css`, `./script.js` et `./manifest.json`.
- **Règle d'exclusion CORS** : Le Service Worker ignore les requêtes vers des origines externes (`url.origin !== location.origin`) et `api.rss2json.com` afin que le navigateur les traite normalement (Network Only), évitant ainsi les blocages CORS avec les CDN Tailwind/Lucide et les flux RSS.
