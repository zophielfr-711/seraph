# Seraph

Un fil de vidéos courtes **en français**, par thèmes que tu choisis, avec des pauses de plus en plus longues. Pour scroller moins, et mieux.

Pas de compte, pas de serveur, pas de pub : tout tourne dans ton navigateur et tes réglages restent chez toi.

## Utiliser

Ouvre le site (GitHub Pages) : `https://zophielfr-711.github.io/seraph/`

1. Choisis tes thèmes (science, espace, musique, danse, histoire…) et ajoutes-en.
2. Colle ta clé YouTube dans **Réglages** (voir plus bas). Sans clé, seul PeerTube fonctionne.
3. Appuie sur **Commencer**.

### Limites et pauses

- Par défaut : 20 vidéos, puis 1 h de pause, 20 vidéos, 2 h, puis 3 h, 4 h, 6 h. Réglable.
- **Mode détox** : 10 vidéos, pauses de 2 h, 4 h puis 8 h, 3 séries maximum par jour, noir et blanc, pas de boucle.
- Le compteur repart à zéro chaque jour à 5 h.
- C'est un outil d'autodiscipline : effacer les données du site remet les pauses à zéro.

### Obtenir une clé YouTube (gratuit, 5 minutes)

1. Va sur https://console.cloud.google.com et crée un projet.
2. Active **YouTube Data API v3**.
3. Identifiants → Créer des identifiants → **Clé API**.
4. Restreins la clé à l'API YouTube Data v3 (et, si tu veux, à l'adresse du site).
5. Colle-la dans Réglages. Elle reste dans ton navigateur et n'est envoyée qu'à Google.

## Filtres

Français uniquement, 90 secondes maximum, minimum de vues, liste de mots exclus (clickbait, storytime, réactions…), chaînes bloquables avec ✕. Le bouton 💡 garde les vidéos qui t'ont appris quelque chose.

## Installer sur téléphone

Ouvre le site dans Chrome (Android) ou Safari (iPhone), puis menu → **Ajouter à l’écran d’accueil** / **Installer l’application**. L’appli se met à jour toute seule : quand une nouvelle version existe, un message apparaît sur l’accueil, et **Réglages → Vérifier les mises à jour** force la vérification.

### Appli Android

Télécharge `Seraph.apk` dans les [Releases](https://github.com/zophielfr-711/seraph/releases/latest) et installe-le. Ensuite l'appli te propose elle-même les nouvelles versions. Détails pour la construire : [APK.md](APK.md).

## Tester les pauses

Ajoute `?fast` à l'adresse : une « heure » dure alors une seconde.

## Contribuer

Le projet est un seul fichier, `index.html`, sans dépendance ni étape de build. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## Vie privée

Voir [PRIVACY.md](PRIVACY.md) : tout reste sur ton téléphone, y compris le fil adapté à ton comportement, qui est facultatif.

## Licence

MIT, voir [LICENSE](LICENSE).
