# FAQ & Dépannage (FR)

### Pourquoi certains flux échouent-ils avec « Failed to fetch » ?
- **Bloqueur de publicités / Extensions de confidentialité** : Des extensions comme uBlock Origin, AdBlock ou Brave Shields peuvent bloquer les appels vers `api.rss2json.com`. Ajoutez votre domaine en liste blanche ou autorisez `api.rss2json.com`.
- **URL invalide ou inaccessible** : Vérifiez que l'adresse du flux RSS/Atom est bien accessible dans votre navigateur.

### Pourquoi des erreurs `HTTP 429` apparaissent-elles ?
`api.rss2json.com` applique une limite de requêtes sur son offre publique gratuite. L'application attend 1,5 seconde entre chaque flux (et 3 secondes après une erreur `429`), mais des actualisations répétées avec beaucoup de flux peuvent déclencher un blocage temporaire. Patientez une minute puis cliquez à nouveau sur **Actualiser**.

### Pourquoi le message « Mode Session (Non sauvegardé) » s'affiche-t-il ?
Si vous ouvrez `index.html` directement via `file://`, certains navigateurs désactivent le `localStorage`. Servez l'application via `http://localhost` ou un hébergement HTTPS.

### Comment fonctionne le mode hors-ligne ?
Après une première visite en ligne, `sw.js` met en cache les fichiers de l'application et `script.js` conserve jusqu'à 300 articles dans le `localStorage`. Hors connexion, les articles en cache restent lisibles ; l'actualisation reprend dès que la connexion est rétablie.
