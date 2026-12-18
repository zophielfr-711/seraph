# Seraph

Un fil de vidéos courtes **en français**, par thèmes que tu choisis, avec des pauses de plus en plus longues. Pour scroller moins, et mieux.

Pas de compte, pas de serveur, pas de pub : tout tourne dans ton navigateur et tes réglages restent chez toi.

## Utiliser

Ouvre le site (GitHub Pages) : `https://zophielfr-711.github.io/seraph/`, ou installe l'appli Android (plus bas).

1. Choisis tes thèmes (science, espace, musique, danse, histoire…). Dans **Explorer**, tape quelques lettres (« ocea ») : Seraph propose « océan », etc. Appui long sur un thème pour régler quand il est proposé (heures, jours, selon ton comportement). Les thèmes que tu ajoutes se suppriment avec ✕.
2. Branche tes sources dans **Explorer > Flux et connexions** (voir ci-dessous). Sans rien faire, PeerTube fonctionne déjà.
3. Appuie sur **Commencer**.

### Sources : un entonnoir

```
SOURCES    YouTube · PeerTube · Dailymotion · Odysee · Bluesky · flux RSS · tes connecteurs · articles
   ↓
FILTRES    pas de contenu IA · mots exclus · clickbait · thèmes sensibles protégés (18+) · âge max des vidéos
   ↓
PAUSES     séries limitées, pauses qui grandissent, mode détox
   ↓
TOI        tu scrolles moins
```

- **Plateformes** intégrées, avec un interrupteur chacune : YouTube (sans clé via une passerelle ouverte, ou avec une clé gratuite pour plus de fiabilité), PeerTube, Dailymotion, Odysee, Bluesky (fils thématiques publics). Les quatre dernières n'ont pas besoin de clé.
- **Flux** : colle l'adresse d'une chaîne YouTube (`youtube.com/@nom`, sans clé), d'une instance PeerTube, ou d'un flux RSS/Atom avec des vidéos (Vimeo, Dailymotion, blogs…).
- **Connecteurs** : un petit fichier JSON qui branche n'importe quelle API ouverte. Voir [CONNECTORS.md](CONNECTORS.md).
- TikTok, Instagram et Facebook n'ont pas de flux ouvert : ils ne peuvent pas être branchés.

### Thèmes et formats

Pour ajouter des thèmes et savoir quel identifiant (domaine PeerTube, fil Bluesky…) correspond à chaque plateforme : [THEMES.md](THEMES.md). Seraph lit les vidéos intégrées, les fichiers MP4 / WebM / MOV / OGV et le HLS (`.m3u8`).

### Publier une vidéo

**Abonnements > Publier une vidéo** : connecte-toi à ton compte PeerTube (gratuit, libre ; [trouver une instance](https://joinpeertube.org/instances)), choisis ta chaîne, une vidéo, un titre, coche les deux cases (droits et charte) et publie. Seraph n'héberge rien : la vidéo va sur ton instance, et peut ensuite être suivie dans Seraph en collant l'adresse de ta chaîne dans « Flux et connexions ». Ton mot de passe sert une fois, n'est pas enregistré et ne va qu'à l'instance choisie. Réservé aux personnes qui n'ont pas besoin d'accord parental.

### Rapidité

Les vidéos PeerTube sont lues directement (lecteur de l'appli) et les 2 suivantes sont préchargées : le démarrage est presque immédiat. Si un fichier ne peut pas être lu, l'appli bascule sur le lecteur du site. L'**Entonnoir** (Explorer) mesure la vitesse de démarrage de chaque source ; les sources lentes passent en fin de fil.

### Qualité

Chaque vidéo reçoit une note : popularité, avis positifs, format vertical (le fil est en 9:16), fraîcheur, chaînes de [`lists.json`](lists.json) (`good` bonus, `bad` écartées, `ai` écartées si le filtre IA est actif). Les vidéos les mieux notées passent d'abord, avec une vidéo de découverte sur cinq. Pour YouTube, le marquage « contenu synthétique » de l'API est aussi utilisé quand il existe.

### Limites et pauses

- Par défaut : 100 vidéos, puis 1 h de pause, 100 vidéos, 2 h, puis 3 h, 4 h, 6 h. Réglable (1 à 100 vidéos par série).
- **Mode détox** : 10 vidéos, pauses de 2 h, 4 h puis 8 h, 3 séries maximum par jour, noir et blanc, pas de boucle.
- Le compteur repart à zéro chaque jour à 5 h.
- Pendant une pause, « Respirer une minute » propose un exercice guidé. **Entonnoir** montre aussi ton bilan de la semaine.
- C'est un outil d'autodiscipline : effacer les données du site remet les pauses à zéro.

### YouTube sans clé, ou avec une clé (facultatif)

Par défaut, YouTube marche **sans rien configurer** : Seraph cherche via une passerelle ouverte (Piped, liste dans les réglages internes) et lit dans le lecteur YouTube. Elle peut être lente ou en panne ; si c'est le cas, un bouton « Fiabiliser YouTube » apparaît. Une clé personnelle, elle, marche toujours :

### Ajouter une clé YouTube (gratuit, guidé)

Touche **Connecter YouTube** (en haut du fil, ou Réglages, ou Flux et connexions). L'assistant tient en **2 étapes** : activer l'API YouTube sur un seul écran Google, puis créer la clé. Il ouvre pour toi chaque page de Google : te connecter, créer un projet « Seraph », activer YouTube Data API v3, créer une clé API. Puis **Coller ma clé** : Seraph lit le presse-papiers, vérifie la clé auprès de Google et active YouTube. Il existe le même assistant pour la clé facultative des résumés IA (Anthropic).

## Filtres

- **Sans contenu IA** (activé par défaut) : écarte les vidéos annoncées comme faites par IA (titre, description, chaîne). Ce n'est pas une vraie détection : une IA non déclarée peut passer, signale-la avec ⚑.
- **Âge maximum** des vidéos (6 mois par défaut), pour ne pas retomber sur de vieilles vidéos oubliées.
- Français, 90 secondes maximum, minimum de vues, liste de mots exclus (clickbait, storytime, réactions…), chaînes bloquables avec ✕. Le bouton 💡 garde les vidéos qui t'ont appris quelque chose.
- **Thèmes sensibles** (alcool, drogues, sexe, insultes, violence) : jamais proposés dans les suggestions. Pour en ajouter un, il faut taper le mot en entier, confirmer un message et cocher « 18 ans ». Réservé aux adultes ; les mineurs déclarés en sont exclus. Seraph ne fournit aucune source adulte : tu choisis toi-même une instance PeerTube ou un connecteur.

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
