# Extracteur Audio

Petite application web statique (un seul fichier `index.html`) pour extraire la bande son (MP3) d'une vidéo YouTube, TikTok, X, SoundCloud, etc., et la télécharger pour l'écouter hors ligne (ex. en voiture).

## Hébergement
- **GitHub Pages** : Settings → Pages → Branch `main`, dossier `/ (root)` → Save. L'app est ensuite disponible sur `https://jbd-afk.github.io/extracteur-audio/`.
- **Pages Free** : déposer simplement `index.html` via FTP dans le dossier `www/` de ton compte Free.

## Fonctionnement
L'application interroge des instances publiques de l'[API Cobalt](https://github.com/imputnet/cobalt) avec repli automatique d'une instance à l'autre. Aucun serveur ni clé d'API n'est nécessaire.

## Avertissement
Usage personnel. Respecte les droits d'auteur et les conditions d'utilisation des plateformes.