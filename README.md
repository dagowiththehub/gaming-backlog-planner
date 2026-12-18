# Phantom Backlog — v1.6.0

PWA de suivi de bibliothèque PlayStation, backlog, wishlist, planning et sessions.

## Installation / mise à jour
1. Exporte une sauvegarde JSON depuis l'application avant toute mise à jour.
2. Remplace les 7 fichiers à la racine du dépôt GitHub Pages par ceux de cette archive.
3. Attends le déploiement GitHub Pages puis ferme et relance la PWA.

La clé de stockage reste `ps-backlog-v5` afin de conserver les données locales existantes.

## Nouveautés 1.6.0
- Remplacement de l'onglet « Priorités » par « Backlog ».
- Catégories du Backlog : Prochain, Besoin de jouer, Peut-être jouer, À refaire, J'ai pas mais faut faire.
- Les jeux « À jouer » classés dans le Backlog sont masqués de la Bibliothèque.
- Les jeux « À jouer » existants sans catégorie sont migrés vers « Peut-être jouer ».
- Wishlist organisée en « Prochaines sorties » et « À acheter ».
- Les ajouts RAWG récupèrent leur date de sortie et sont classés automatiquement selon cette date.
- Les jaquettes de la Bibliothèque et de la Wishlist sont affichées avec des images HTML.
