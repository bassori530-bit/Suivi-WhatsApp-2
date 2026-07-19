# Suivi WhatsApp — installer sur Android

Cette app fonctionne toute seule (pas de serveur, pas de base de données) : tout est stocké sur le téléphone. Pour obtenir une vraie icône installable avec "Ajouter à l'écran d'accueil", il faut simplement l'héberger quelque part en https — GitHub Pages est gratuit et ne demande aucune ligne de commande.

## Déployer avec GitHub Pages (10 minutes, gratuit)

1. Va sur [github.com](https://github.com) et crée un compte si tu n'en as pas.
2. Clique sur **New repository**. Donne-lui un nom, par exemple `suivi-whatsapp`. Laisse-le "Public". Clique **Create repository**.
3. Sur la page du repo, clique **Add file → Upload files**.
4. Glisse-dépose les 5 fichiers de ce dossier : `index.html`, `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`.
5. Clique **Commit changes**.
6. Va dans **Settings → Pages** (menu de gauche).
7. Sous "Build and deployment", choisis la branche `main` et le dossier `/ (root)`, puis **Save**.
8. Attends 1-2 minutes. Ton app sera en ligne à une adresse du type :
   `https://TON-NOM-UTILISATEUR.github.io/suivi-whatsapp/`

## Installer sur Android

1. Ouvre cette adresse dans **Chrome** sur ton téléphone Android.
2. Chrome propose automatiquement "Ajouter à l'écran d'accueil" (ou : menu ⋮ → **Installer l'application**).
3. Valide — une icône avec le logo de l'app apparaît sur ton écran d'accueil, comme une vraie app. Elle s'ouvre en plein écran, sans barre de navigateur.

## Installer sur un deuxième téléphone

1. Ouvre le même lien GitHub Pages dans Chrome sur l'autre téléphone, et installe l'app de la même façon (menu ⋮ → **Installer l'application**).
2. Les données ne se transfèrent **pas** automatiquement — chaque téléphone garde sa propre liste stockée localement.
3. Pour copier tes clients d'un téléphone à l'autre : sur le premier, ouvre **Exporter mes clients**, copie le texte affiché. Sur le second, ouvre **Importer depuis Excel** → colle-le dans la zone "copier-coller" → **Importer les clients**.

## Important à savoir

- **Tes données restent sur ton téléphone** (stockage local du navigateur). Si tu changes de téléphone ou vides le cache de Chrome, la liste de clients est perdue — pense à exporter/copier tes données importantes de temps en temps si besoin.
- Ce n'est pas une app publiée sur le Play Store — c'est un site web installable, ce qui est la seule façon d'obtenir une icône "1 tap" sans passer par une installation manuelle de fichier .apk.
- Tu peux mettre à jour l'app plus tard en re-uploadant simplement un nouveau `index.html` sur GitHub.
