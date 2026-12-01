# Guide Utilisateur (FR)

## 1. Ajouter un flux RSS / Atom

Cliquez sur **Ajouter un flux** dans la barre supérieure :
1. Saisissez l'URL du flux RSS ou Atom (ex. `https://www.lemonde.fr/rss/une.xml`).
2. Indiquez éventuellement un titre personnalisé.
3. Sélectionnez un dossier existant ou créez un nouveau dossier.

Au premier démarrage, trois flux par défaut sont préconfigurés (`Le Monde`, `Korben`, `Science & Vie`).

## 2. Scanner automatique de flux RSS

Cliquez sur **Trouver un flux RSS** pour détecter le flux d'un site web :
1. Saisissez le nom de domaine ou l'URL du site (ex. `www.futura-sciences.com`).
2. Le scanner récupère le HTML de la page via des proxys CORS publics (`api.allorigins.win`, puis `api.codetabs.com`) et recherche les balises `<link type="application/rss+xml">` ou `atom+xml`.
3. Si aucune balise n'est trouvée, il teste les chemins courants (`/feed`, `/rss`, `/rss.xml`, `/atom.xml`).
4. Personnalisez le titre et le dossier de destination, puis cliquez sur **Ajouter ce flux**.

## 3. Explorateur Google Actualité

Cliquez sur **Explorer Google Actualité** :
1. Entrez un sujet ou mot-clé (ex. `Jardinage`, `Cryptomonnaie`, `Cinéma`).
2. L'outil génère dynamiquement un flux RSS Google News (`https://news.google.com/rss/search?q=...&hl=fr&gl=FR&ceid=FR:fr`) et le valide.
3. Cliquez sur **+ Ajouter** pour l'ajouter dans le dossier `Actualités`.

## 4. Dossiers, Statut de lecture & Favoris

- **Dossiers** : Renommez n'importe quel dossier depuis la barre latérale. Les flux sans catégorie sont placés dans `Général`.
- **Lu / Non lu** : Ouvrir un article le marque automatiquement comme lu. Vous pouvez aussi basculer son état manuellement ou utiliser **Marquer tout lu** pour la vue active.
- **Favoris** : Ajoutez des articles en favoris pour les retrouver dans la vue dédiée, même si les flux évoluent.

## 5. Sauvegarde & Restauration (JSON)

Dans le bas de la barre latérale (**Sauvegarde**) :
- **Exporter** : Télécharge un fichier `rss_backup_YYYY-MM-DD.json` contenant vos flux, favoris et articles lus.
- **Importer** : Restaure votre configuration complète à partir d'un fichier `.json` exporté précédemment.

## 6. Installation en tant que PWA

Lorsque l'application est servie en HTTPS (ou `localhost`), les navigateurs compatibles affichent une bannière **Installer l'application** permettant d'utiliser RSS Reader comme une application autonome sur ordinateur ou mobile.
