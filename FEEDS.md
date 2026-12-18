# Publier une source (créateur)

> Ce fichier décrit les sources de **créateurs** (publications, onglet Abonnements). Pour brancher des **vidéos** dans ton fil (chaîne YouTube, PeerTube, flux RSS), voir « Flux et connexions » dans le [LISEZMOI](README.md) ; pour brancher une API, voir [CONNECTORS.md](CONNECTORS.md).


Une source Seraph est un fichier JSON public. Tu peux l'héberger où tu veux (GitHub Pages, ton site, un serveur). Aucune inscription, aucune validation : les gens s'abonnent en collant l'adresse du fichier dans **Abonnements > Créateurs**.

```json
{
  "version": 1,
  "name": "Ton nom",
  "bio": "Une phrase sur ce que tu partages.",
  "topic": "Voyage",
  "site": "https://exemple.fr",
  "posts": [
    {
      "id": "1",
      "date": "2026-12-18",
      "title": "Titre de la publication",
      "text": "Quelques lignes.",
      "image": "https://exemple.fr/photo.jpg",
      "url": "https://exemple.fr/article"
    }
  ]
}
```

- `version`, `name` et `posts` sont obligatoires. `image` et `url` sont facultatifs et doivent commencer par `https://`.
- Le serveur doit autoriser la lecture depuis l'appli (en-tête `Access-Control-Allow-Origin: *`). GitHub Pages le fait déjà.
- L'appli ne garde que les 30 publications les plus récentes et affiche le texte tel quel, sans code.
- Respecte la [charte](PRIVACY.md#charte-des-créateurs) : contenu positif et utile.

Pour obtenir un badge de vérification, voir [VERIFY.md](VERIFY.md).
