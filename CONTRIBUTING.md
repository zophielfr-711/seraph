# Contribuer à Seraph

Merci de vouloir aider. Quelques règles pour garder le projet simple.

- **Un seul fichier** : tout est dans `index.html`. Pas de framework, pas de build, pas de dépendance. Seule exception : hls.js, chargé à la demande pour lire le HLS (`.m3u8`) sur les appareils qui ne le lisent pas, avec une vérification d'intégrité (SRI) sur une version fixée.
- **Vie privée d'abord** : rien n'est envoyé à un serveur à nous. Les clés API et les réglages restent dans le navigateur de la personne.
- **Anti-scroll** : toute nouveauté doit aider à scroller moins, pas plus. Pas de défilement infini, pas de notifications, pas de compteurs de likes.
- **Contenu** : le projet vise des contenus en français, tous publics. Le dépôt ne contient et n'accepte aucune source ni aucun contenu sexuellement explicite. L'utilisateur adulte peut brancher lui-même sa source (thème sensible + connecteur), derrière un message et une confirmation 18 ans.

## Idées bienvenues

- De nouvelles sources de vidéos courtes avec une API publique et un lecteur intégrable : en général un connecteur JSON ([CONNECTORS.md](CONNECTORS.md)), ou une fonction `buildXxx` dans `index.html` si le JSON ne suffit pas.
- De meilleurs filtres anti-clickbait et de meilleurs thèmes par défaut.
- Des améliorations d'accessibilité et de l'interface sur téléphone.
- Une liste partagée de chaînes de qualité par thème.

## Listes partagées

[`lists.json`](lists.json) contient trois listes de noms de chaînes : `ai` (chaînes de contenu généré par IA, écartées quand le filtre est actif), `good` (chaînes de qualité, favorisées), `bad` (écartées). Propose un ajout par pull request en indiquant une preuve (lien, capture) : pas de liste sans justification.

## Proposer un changement

1. Ouvre une *issue* pour en parler, sauf pour une petite correction.
2. Fais un *fork*, modifie `index.html`, teste avec `python3 -m http.server` puis ouvre `http://localhost:8000/?fast`.
3. Ouvre une *pull request* qui explique ce qui change et pourquoi.

## Nouvelle version

Quand tu changes `index.html`, change aussi la ligne `const VERSION = '...'` en haut du script. C'est ce qui déclenche le message « Nouvelle version disponible » chez les utilisateurs. Pour l'appli Android, pousse aussi un tag `v…` (voir [APK.md](APK.md)).
