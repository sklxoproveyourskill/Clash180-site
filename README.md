# CLASH180 — Site

Version web compilée du prototype CLASH180, avec Air Hockey contre trois niveaux d’IA.

Site : https://sklxoproveyourskill.github.io/Clash180-site/
Sources privées : https://github.com/sklxoproveyourskill/Clash180
Commit source : 349b833e2360f111e7a3820a6c93f8c1690d613d

Ce dépôt public contient uniquement la version web compilée, les polices, les icônes, le manifest PWA et le service worker. GitHub Pages publie la branche main depuis la racine du dépôt. La compilation est configurée pour le chemin /Clash180-site/.

## Mise à jour

1. Modifier et tester le projet dans le dépôt source Clash180.
2. Exécuter `npm.cmd ci`, `npm.cmd run build:pages` puis `npm.cmd run test:pages` dans ce projet.
3. Synchroniser le contenu généré de `dist-pages/` vers ce dépôt, en conservant le README, `.nojekyll` et `.git`, et en retirant les anciens fichiers générés devenus inutiles.
4. Actualiser la référence du commit source, créer un commit puis l’envoyer sur main. GitHub Pages déclenche le déploiement.

Ne pas modifier les fichiers JavaScript compilés à la main. Le build standard `dist/` cible la racine d’un domaine et ne convient pas à cette adresse GitHub Pages.