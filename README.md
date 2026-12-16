# URSAPP Mobile (PWA)

Application mobile : recherche de contacts et suivi des contrôles à faire, installable depuis Chrome (Android).
Elle utilise la même API Apps Script que l'application principale (`config.js`).

## Mise en ligne avec GitHub Pages
1. Créez un dépôt GitHub (ex. `mobile`), **public**.
2. « Add file » > « Upload files » : glissez **le contenu** de ce dossier (pas le ZIP), puis « Commit changes ».
3. « Settings » > « Pages » > Source : « Deploy from a branch », branche `main`, dossier `/ (root)` > Save.
4. Après 1 à 2 minutes, l'app est à `https://<votre-utilisateur>.github.io/<depot>/`.

## Installation sur Android
Ouvrez l'adresse dans Chrome, connectez-vous : le bouton « Installer l'app » apparaît en haut,
sinon menu ⋮ > « Installer l'application ».

## Logo
Ajoutez `ursapp.png` (le logo de l'application principale) à la racine : il s'affiche dans la barre du haut.

## Icônes
`icon-192.png` et `icon-512.png` sont provisoires : remplacez-les par vos icônes (mêmes noms, mêmes tailles).

## Dépannage
- Chrome sur PC > F12 > Application > Manifest : les erreurs d'installation y sont listées.
- Après une mise à jour, rechargez avec Ctrl+Maj+R (ou videz les données du site) pour renouveler le cache.
