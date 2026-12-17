# Project Budget Management — site vitrine

Site vitrine responsive en français, avec une page d’administration statique de démonstration.

## Structure
- `index.html` : page publique de présentation
- `style.css` : styles responsive
- `script.js` : interactions légères
- `admin/index.html` : maquette d’administration (pas de connexion ni de statistiques réelles)
- `downloads/app.apk` : emplacement prévu pour le fichier APK

## Publier avec GitHub Pages
Dans le dépôt GitHub : **Settings → Pages → Deploy from a branch**, choisir `main` et `/(root)`, puis enregistrer.

## Important — limites de la maquette
GitHub Pages héberge des fichiers statiques. La page `/admin` n’est pas protégée et ne doit pas être considérée comme un espace privé. Elle ne collecte pas les visites ou téléchargements. Pour une administration réelle, ajouter un backend, une authentification sécurisée et une base de données. Ne pas publier de secrets, mots de passe ou données confidentielles dans ce dépôt.

## Ajouter l’APK
Déposer le fichier APK final dans `downloads/` et le nommer `app.apk`. Le bouton de téléchargement pointe vers `downloads/app.apk`.

Les chiffres présents dans les visuels du site public sont explicitement des exemples illustratifs et ne décrivent pas des données réelles.
