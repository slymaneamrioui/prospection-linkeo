# Prospection Linkeo Québec — notes pour Claude

Appli web statique (GitHub Pages) installable sur téléphone, en français (tutoiement). Projet indépendant : aucun lien avec le CRM Optimisation (France).

## Fichiers
- `index.html` : structure et styles. Aucun script en ligne (CSP dans la balise meta : toute nouvelle source externe doit y être ajoutée).
- `config.js` : configuration Firebase du projet Linkeo (null = données sur l'appareil seulement).
- `core.js` : stockage (Firebase Auth + Firestore, ou stockage local) et écran de connexion.
- `app.js` : l'appli (session d'appels, leads, import Excel, rappels, fins de contrat, points et cadeaux, sauvegarde).
- `sw.js` : service worker (incrémenter `CACHE` à chaque mise en ligne).

## Données (Firestore)
`users/{uid}/leads` et `users/{uid}/config/cadeaux`, pour le propriétaire du compte seulement.

## Règles
- Tester sur mobile (Playwright, appareil iPhone) avant chaque mise en ligne.
- Ne jamais committer de leads ni de fichiers de sauvegarde (`sauvegarde-linkeo-*.json`).
