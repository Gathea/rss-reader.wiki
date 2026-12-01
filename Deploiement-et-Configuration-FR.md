# Déploiement & Configuration (FR)

## 1. Développement local

Servez le dossier du projet avec n'importe quel serveur HTTP statique :

```bash
# Python 3
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Ouvrez `http://localhost:8080`. Le `localStorage` et le Service Worker fonctionnent tous deux sur `localhost`.

## 2. GitHub Pages

1. Ouvrez **Settings → Pages** dans votre dépôt GitHub.
2. Sélectionnez la branche `main` et le dossier `/ (root)`, puis enregistrez.
3. GitHub Pages sert automatiquement l'application en **HTTPS**, ce qui active l'installation PWA et le mode hors-ligne.

## 3. Hébergement Apache (`.htaccess.txt` & `robots.txt`)

Si vous hébergez RSS Reader sur un serveur Apache privé :
- **`robots.txt`** est inclus pour empêcher l'indexation par les moteurs de recherche (`Disallow: /`).
- **`.htaccess.txt`** fournit un modèle optionnel incluant :
  - L'en-tête `X-Robots-Tag "noindex, nofollow"`.
  - Des règles `mod_rewrite` de redirection canonique HTTPS + `www` (pensez à remplacer `www.gaillard-thierry.fr` par votre propre domaine avant de renommer `.htaccess.txt` en `.htaccess`).
