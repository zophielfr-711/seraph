# Ajouter et régler des thèmes

Un **thème** est un sujet que Seraph cherche pour toi (science, danse, bricolage…). Ce document explique comment en ajouter, quoi écrire dans chaque champ, et quel **identifiant** correspond à chaque plateforme.

## 1. Ajouter un thème (dans l'appli)

1. Ouvre **Explorer**.
2. Tape quelques lettres dans la barre de recherche (« ocea ») : Seraph propose « océan », etc. Touche la suggestion, ou valide ton propre mot.
3. Le thème apparaît dans la grille, activé. Touche une tuile pour l'activer ou la désactiver.
4. Un thème que tu as ajouté se supprime avec ✕.
5. **Appui long** sur une tuile (clic droit sur ordinateur) : l'éditeur du thème s'ouvre (voir section 3).
6. Les changements s'appliquent au **prochain rafraîchissement** du fil.

Les thèmes sensibles (alcool, drogues, sexe, insultes, violence) ne se créent pas comme ça : message d'avertissement, confirmation et case « 18 ans » obligatoires. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

## 2. Les champs d'un thème

| Champ | Rôle | Exemple |
|---|---|---|
| `name` | Nom affiché sur la tuile (30 caractères max). | `Espace` |
| `q` | **Mots cherchés** sur toutes les plateformes. C'est le champ le plus important. | `astronomie espace` |
| `on` | Thème actif ou non. | `true` |
| `host` | **Domaine PeerTube** où chercher ce thème (facultatif). | `https://peertube.fr` |
| `bsky` | **Fil Bluesky** fixe pour ce thème (facultatif). | `https://bsky.app/profile/…/feed/…` |
| `when` | Horaires, jours et humeur où le thème est proposé (facultatif). | 18:00 → 23:00 |
| `sensitive` | Thème adulte, créé uniquement par le parcours 18 ans. | |

Dans l'appli, `name`, `host`, `bsky` et `when` se règlent dans l'éditeur (appui long). `q` est le mot que tu as tapé en créant le thème : pour le changer, supprime le thème et recrée-le avec d'autres mots.

## 3. Quel identifiant pour quelle plateforme ?

Chaque plateforme cherche à sa façon. Le tableau dit ce que Seraph envoie, et quel identifiant tu peux fournir toi-même.

| Plateforme | Ce que Seraph utilise | Identifiant à fournir (facultatif) | Clé ? |
|---|---|---|---|
| **YouTube** | `q` + « #shorts », en français, durée max, vidéos récentes | Aucun par thème. Pour suivre une chaîne précise : son adresse `youtube.com/@nom` ou `youtube.com/channel/UC…` dans **Flux et connexions** | Clé gratuite (2 étapes) ou passerelle ouverte |
| **PeerTube** | `q` sur le moteur SepiaSearch (tout PeerTube) | `host` : le **nom de domaine d'une instance**, par exemple `peertube.fr` (sans `https://` ni `/`). Seraph cherche alors seulement chez elle | Non |
| **Dailymotion** | `q`, en français | Aucun par thème. Une chaîne précise : `dailymotion.com/rss/user/NOM` dans les flux | Non |
| **Odysee** | `q` | Aucun par thème | Non |
| **Bluesky** | Cherche des fils (« feeds ») qui portent le nom du thème ou `q`, puis garde leurs vidéos en français | `bsky` : l'adresse d'un fil, `https://bsky.app/profile/NOM/feed/CLÉ`, ou `at://did:plc:…/app.bsky.feed.generator/CLÉ` | Non |
| **Flux RSS / chaînes** | Pas de thème : un flux porte son propre nom | L'adresse du flux, dans **Flux et connexions** | Non |
| **Connecteurs JSON** | `q` remplace `{q}` dans l'adresse du connecteur | Voir [CONNECTORS.md](CONNECTORS.md) | Selon l'API |

### Trouver le domaine d'une instance PeerTube

1. Choisis-en une sur [joinpeertube.org/instances](https://joinpeertube.org/instances) (filtre la langue « Français »).
2. Garde juste le domaine : `https://exemple.tv/` devient `exemple.tv`.
3. Vérifie qu'elle répond : ouvre `https://exemple.tv/api/v1/videos?count=1` dans ton navigateur. Tu dois voir du JSON qui contient `"total"`. Sinon, ce n'est pas une instance PeerTube ou elle bloque l'accès.
4. Colle `exemple.tv` dans **Domaine PeerTube de ce thème** (éditeur du thème).
5. Enlève le domaine pour revenir à la recherche sur tout PeerTube.

Si l'instance est en panne, Seraph l'ignore sans bloquer le fil.

### Trouver un fil Bluesky

1. Ouvre [bsky.app](https://bsky.app) et cherche un fil (« Feeds ») à ton sujet, par exemple en français.
2. Ouvre-le : l'adresse ressemble à `https://bsky.app/profile/quelquun.bsky.social/feed/nom-du-fil`.
3. Colle cette adresse dans **Fil Bluesky de ce thème**.

Seraph lit les fils publics sans compte. Il ne garde que les posts **avec une vidéo**, écrits en **français**, sans étiquette de contenu signalé. Sans adresse, il choisit lui-même des fils populaires qui portent le nom du thème. Exemples de fils francophones trouvés en testant (à vérifier, ils peuvent changer) :

| Thème | Fil |
|---|---|
| Espace | `at://did:plc:gap7iwb64gr5ovmipt7kjfs2/app.bsky.feed.generator/aaads7wlqpw5o` (Actu Espace FR) |
| Musique | `at://did:plc:cmxnnb2r5sjgzytlugrtfvjx/app.bsky.feed.generator/aaag7n5djlixm` |
| Histoire | `at://did:plc:5ciohp4bj4mx55rvr3zybnfw/app.bsky.feed.generator/t-d15eec53207e92fd` |
| Lecture | `at://did:plc:5wand6ii6zihiyv6igrvp6h4/app.bsky.feed.generator/aaancayfviudu` (Lecture FR) |
| Jeux vidéo | `at://did:plc:ioss7o3dfnfeaghc6f5pshv3/app.bsky.feed.generator/aaamsyap524oi` |

Limites : les vidéos sont rares dans un fil (comptes 1 à 5 pour 50 posts), et Bluesky ne donne pas la durée avant la lecture : certaines vidéos dépassent donc la durée maximum réglée.

## 4. Bien choisir `q`

- **2 à 4 mots**, en français : `astronomie espace` marche mieux que `espace`, qui ramène aussi des jeux vidéo.
- **Précis plutôt que large** : `bricolage DIY astuce` plutôt que `bricolage`.
- **Évite** les mots de ta liste d'exclusions (clickbait, storytime, réaction…) : ils feraient disparaître les résultats.
- Un thème **trop étroit** donne peu de vidéos, un thème **trop large** donne du bruit. Teste, puis ajuste.
- Les mots sensibles sont détectés : ils déclenchent le parcours 18 ans (ou un refus pour l'automutilation, avec le 3114).

## 5. Tester un thème

1. Active **seulement** ce thème, puis touche **Commencer** (ou rafraîchis le fil).
2. Ouvre **Explorer > Entonnoir** : tu vois combien de vidéos chaque source a trouvées, et pourquoi des vidéos ont été écartées (IA, mots exclus, trop vieilles…).
3. Peu de résultats ? Élargis `q`, augmente l'âge maximum, baisse le minimum de vues, ou active une source de plus dans **Flux et connexions**.
4. Pour tester les pauses sans attendre, ajoute `?fast` à l'adresse du site.

## 6. Formats vidéo acceptés

| Format | Où | Remarque |
|---|---|---|
| Lecteur intégré (YouTube, PeerTube, Dailymotion, Odysee, Vimeo) | Plateformes, flux, connecteurs (`embed`) | Aucun réglage |
| **MP4, M4V, WebM, MOV, OGV** | Connecteurs (`file`), flux RSS (`enclosure`, `media:content`) | Si l'appareil ne sait pas lire le format, la vidéo est ignorée (MOV sur certains Android, par exemple) |
| **HLS (`.m3u8`)** | Bluesky, connecteurs (`file`), flux RSS | Lecture native quand l’appareil le permet (iPhone, Safari, Chrome récent) ; sinon, Seraph charge **hls.js** (bibliothèque libre) au premier besoin, avec vérification d'intégrité |
| Vidéos verticales (9:16) ou horizontales | Tout | Les verticales sont mieux notées, les autres restent acceptées |

## 7. Ajouter un thème par défaut (développeurs)

Dans `index.html`, la liste `DEF.themes` contient les thèmes de départ :

```js
{ name: 'Espace', q: 'astronomie espace', on: true, bsky: 'https://bsky.app/profile/…/feed/…', host: 'https://exemple.tv' }
```

- `bsky` et `host` sont facultatifs.
- Change ensuite `const VERSION` en haut du script, pour que l'appli propose la mise à jour (voir [CONTRIBUTING.md](CONTRIBUTING.md)).
- Les utilisateurs qui ont déjà des thèmes enregistrés ne voient pas un nouveau thème par défaut : il leur faut l'ajouter à la main (section 1).
