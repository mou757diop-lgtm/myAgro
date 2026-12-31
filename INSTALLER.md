# MY AGRO — Mettre l'application en ligne et l'installer

Une application installable doit être **hébergée en HTTPS** (avoir un vrai lien). Un fichier ouvert depuis le téléphone ne peut pas s'installer. L'hébergement ci-dessous est gratuit.

## Les 6 fichiers à publier (tous ensemble, au même endroit)

`index.html` · `manifest.webmanifest` · `sw.js` · `icon-192.png` · `icon-512.png` · `apple-touch-icon.png`

## Méthode 1 : GitHub Pages (faisable depuis un téléphone)

1. Crée un compte gratuit sur **github.com**.
2. Appuie sur **+** puis **New repository**. Nom : `myagro`. Choisis **Public**, puis **Create repository**.
3. Sur la page du dépôt, appuie sur **uploading an existing file**. Sélectionne les **6 fichiers** (ne mets pas le zip : GitHub ne le décompresse pas), puis appuie sur **Commit changes**.
4. Va dans **Settings** puis **Pages**. Sous « Build and deployment », choisis **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
5. Attends 1 à 2 minutes. L'adresse est : `https://TON-NOM-GITHUB.github.io/myagro/`

Si les menus de GitHub sont difficiles à utiliser sur téléphone, active « Site pour ordinateur » dans le menu du navigateur.

## Méthode 2 : Netlify Drop (depuis un ordinateur)

Ouvre **app.netlify.com/drop** et glisse le dossier décompressé (celui qui contient les 6 fichiers). Tu reçois un lien tout de suite.

## Installer l'application

- **Android (Chrome)** : ouvre le lien, puis utilise le bouton **« Installer l'application »** sur l'accueil, ou le menu ⋮ → **Installer l'application** / **Ajouter à l'écran d'accueil**.
- **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**.

Tu peux ensuite partager le lien à d'autres agriculteurs : chacun l'installe sur son téléphone.

## À savoir

- **Tes données ne suivent pas.** Les parcelles, dépenses, etc. déjà saisies dans le fichier ouvert directement sont enregistrées ailleurs que dans la version en ligne. Elles ne sont pas transférées : la version en ligne démarre vide.
- **Les données restent sur chaque téléphone.** Elles ne sont pas partagées entre téléphones. Si tu vides les données du navigateur, elles disparaissent.
- **Hors connexion :** l'application s'ouvre et fonctionne sans internet. La météo et l'analyse IA ont besoin d'internet.
- **Clé API :** chaque personne saisit sa propre clé dans ⚙️ Configuration de l'IA. Ne mets jamais ta clé dans les fichiers publiés.
- **Mettre à jour :** remplace `index.html` dans GitHub (Add file → Upload files). Les téléphones récupèrent la nouvelle version à la prochaine ouverture avec internet.
