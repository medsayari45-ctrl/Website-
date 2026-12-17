# Project Budget Management — Site promotionnel

Ce projet contient :
- `index.html` : site promotionnel public responsive en français
- `admin/index.html` : maquette de panneau d’administration
- `downloads/` : dossier prévu pour le fichier APK

## Publication gratuite sur GitHub Pages

1. Créez un dépôt GitHub nommé `username.github.io` (remplacez `username` par votre identifiant GitHub).
2. Importez les fichiers et dossiers de ce projet à la racine du dépôt.
3. Dans GitHub : **Settings → Pages** puis choisissez **Deploy from a branch**, branche `main`, dossier `/root`.
4. Enregistrez et attendez la publication. Le site sera accessible à `https://username.github.io/`.

## Activer le téléchargement APK

1. Placez votre APK dans `downloads/`, par exemple `downloads/project-budget-management.apk`.
2. Dans `index.html`, trouvez `const APK_URL = "";` et remplacez par :
   `const APK_URL = "downloads/project-budget-management.apk";`
3. Mettez à jour `APP_VERSION`, `APK_SIZE` et `UPDATED`.

## Limites importantes de la maquette Admin

La page `/admin` est uniquement une maquette visuelle fonctionnelle localement :
- pas de vraie authentification administrateur ;
- les paramètres sont sauvegardés dans le navigateur local uniquement ;
- le compteur n’est pas un compteur global de téléchargements.

Pour un panneau réellement privé, des paramètres publiés sur le site et des statistiques globales, il faut ajouter une API/base de données et une authentification (par exemple Supabase ou Firebase). Ne saisissez aucun mot de passe ou secret dans les fichiers HTML publics.

## Personnalisation

Modifiez les textes, fonctionnalités, coordonnées de support et captures d’écran dans `index.html`. Le visuel de tableau de bord présent est une illustration fictive à remplacer par des captures réelles de l’application.
