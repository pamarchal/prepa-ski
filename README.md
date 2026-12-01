# Prépa Ski

Web app de préparation physique au ski (30 nov. 2026 → 29 janv. 2027). Elle tient en un seul fichier `index.html`, sans framework ni build.

## Fichiers

- `index.html` : toute l'app (écrans, programme, sauvegarde)
- `sw.js` : fonctionnement hors connexion (salle sans réseau)
- `manifest.webmanifest`, `icon.png` : installation sur l'écran d'accueil
- `img/` : illustrations des mouvements

## Mise en ligne (GitHub Pages)

1. Crée un dépôt, par exemple `prepa-ski`, et pousse-y le contenu de ce dossier.
2. Va dans Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. L'app est disponible sur `https://<ton-compte>.github.io/prepa-ski/`.

## Installation sur les téléphones

- **iPhone (Safari)** : ouvre l'URL, touche Partager, puis « Sur l'écran d'accueil ».
- **Android (Chrome)** : ouvre l'URL, menu ⋮, puis « Ajouter à l'écran d'accueil » ou « Installer l'application ».

Les données (charges, coches) restent sur chaque téléphone. Ne vide pas les données du site dans les réglages du navigateur.

## Ajouter une illustration

Toutes les illustrations sont fournies. Pour en remplacer une, dépose une image nommée `img/<id>-<étape>.png` (étapes 1, 2, 3).

| id | exercice |
|---|---|
| presse | Presse à cuisses |
| curl | Flexion des jambes |
| abduction | Abduction des hanches |
| mollets | Mollets assis |
| presse1 | Presse à une jambe |
| extension | Extension des jambes |
| hanches | Extension de hanches |
| adduction | Adduction des hanches |
| squat | Squat lent |
| chaise | Chaise au mur |
| pont | Pont fessier |
| transferts | Transferts d'appui |
| equilibre | Équilibre sur une jambe |

Après chaque modification, augmente le numéro de `prepaski-v2` dans `sw.js` (v3, v4…) pour que les téléphones récupèrent la nouvelle version.

## Tester une autre semaine

Ajoute `?date=2026-12-14` à l'URL pour voir l'app comme si on était à cette date.
