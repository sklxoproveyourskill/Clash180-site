# CLASH180 — Site

Version web compilée du prototype CLASH180, avec Air Hockey contre trois niveaux d’IA.

Sources : https://github.com/sklxoproveyourskill/Clash180
Commit source : 4736a9f60935acfb255f026fb15499d1d2f03bde

Ce dépôt contient le contenu de `dist/`, les polices, les icônes, le manifest PWA et le service worker. Les fichiers sont destinés à un hébergement statique HTTPS à la racine d’un domaine. L’hébergement n’est pas activé par la création de ce dépôt. Un déploiement dans un sous-répertoire requiert une configuration adaptée de la base Vite et des chemins PWA dans le dépôt source.

## Mise à jour

1. Modifier et tester le projet dans le dépôt Clash180.
2. Exécuter `npm.cmd ci` puis `npm.cmd run build` dans ce projet.
3. Synchroniser le contenu généré de `dist/` vers ce dépôt, en conservant ce README et `.git` et en retirant les anciens fichiers générés devenus inutiles.
4. Actualiser la référence du commit source, puis créer un commit et l’envoyer sur GitHub.

Ne pas modifier les fichiers JavaScript compilés à la main.