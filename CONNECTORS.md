# Connecteurs : brancher une autre plateforme

Un connecteur est un petit fichier JSON qui dit à Seraph comment chercher des vidéos sur une API ouverte. Tu le colles dans **Explorer > Flux et connexions > Ajouter un connecteur**, ou tu publies le fichier quelque part et tu colles son adresse.

```json
{
  "version": 1,
  "name": "Ma plateforme",
  "url": "https://exemple.fr/api/videos?search={q}&lang=fr",
  "items": "data.results",
  "map": {
    "id": "uuid",
    "title": "name",
    "channel": "author.name",
    "duration": "duration",
    "embed": "embedUrl",
    "file": "mp4Url"
  },
  "embedTemplate": "https://exemple.fr/embed/{id}",
  "testQuery": "nature",
  "adult": false
}
```

- `url` : adresse https de recherche, avec `{q}` à la place du mot cherché. L'API doit autoriser la lecture depuis l'appli (en-tête `Access-Control-Allow-Origin: *`) ; dans l'APK Android, c'est presque toujours bon.
- `items` : chemin vers la liste de résultats dans la réponse (`data.results`, `list`…).
- `map` : où trouver, dans chaque résultat, `id` et `title` (obligatoires), puis `channel`, `duration` (en secondes), et soit `embed` (adresse https d'un lecteur intégrable), soit `file` (vidéo directe : `.mp4`, `.webm`, `.mov`, `.ogv` ou flux HLS `.m3u8`). Sans `embed`, `embedTemplate` fabrique l'adresse avec `{id}`.
- `adult` : `true` si la source est pour adultes. Elle n'est alors interrogée que pour tes thèmes sensibles, et il faut cocher « 18 ans ». Un connecteur dont le nom ou le domaine évoque un contenu sensible est traité comme tel. Interdit aux mineurs.
- Tes filtres s'appliquent à tout : anti-IA, mots exclus, durée maximum, pauses.

Seraph ne fournit aucun connecteur pour des sites adultes : c'est à toi de les écrire ou de les trouver, et d'en assumer le contenu.
