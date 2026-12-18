# Vie privée et licence

**Licence.** Seraph est un logiciel libre sous licence MIT (voir [LICENSE](LICENSE)).

**Où sont tes données.** Ton nom, ta photo, tes réglages, ta liste « Appris » et ce que tu regardes sont enregistrés uniquement dans l'appli, sur ton téléphone. Seraph n'a pas de serveur, pas de compte et n'envoie rien à ses auteurs.

**Services externes.** Pour trouver et afficher des vidéos, l'appli contacte :
- PeerTube, via Sepia Search (sepiasearch.org), et les instances PeerTube qui hébergent les vidéos ;
- YouTube (API et lecteur), seulement si tu actives cette source et ajoutes ta clé (les flux de chaînes YouTube n'ont pas besoin de clé) ;
- Dailymotion (api.dailymotion.com) et Odysee (lighthouse.odysee.com, api.na-backend.odysee.com), si tu actives ces plateformes ;
- Bluesky (public.api.bsky.app, video.bsky.app) si tu actives cette plateforme, et jsDelivr (cdn.jsdelivr.net) pour charger hls.js, seulement quand une vidéo HLS doit être lue ;
- les flux, instances PeerTube et connecteurs que **tu** ajoutes toi-même (voir plus bas) ;
- HAL (api.archives-ouvertes.fr), OpenAlex (api.openalex.org) et CNRS Le journal (lejournal.cnrs.fr), pour l'onglet Abonnements > Articles ;
- Anthropic (api.anthropic.com), seulement si tu ajoutes ta propre clé IA dans les réglages : le texte de l'article que tu demandes à résumer lui est alors envoyé.

Ces services voient ton adresse IP et appliquent leurs propres règles.

**Fil adapté (facultatif).** Si tu l'acceptes, l'appli observe pendant que tu regardes : durée de visionnage, vidéos passées vite, vidéos gardées, chaînes bloquées. Elle en déduit des scores par thème et par chaîne, et un « ton » général (tu passes vite sur tout, ou tu restes). Elle s'en sert pour trier ta sélection, y compris vers des contenus plus légers quand tu passes vite sur tout. Ces scores restent sur ton téléphone. Tu peux couper cette fonction ou tout effacer à tout moment : **Profil, Réglages, Vie privée**.

Ce n'est pas un outil médical et il ne remplace pas une aide. En France, le 3114 répond 24 h sur 24 si tu penses au suicide.

**Abonnements et likes.** Les chaînes suivies et les « j'aime » sont enregistrés sur ton téléphone uniquement.

**Changements.** Quand ces règles changent, l'écran « Licence et vie privée » est affiché de nouveau et doit être accepté.

## YouTube sans clé

Sans clé personnelle, les thèmes que tu cherches sont envoyés à une passerelle ouverte Piped (exploitée par des tiers, qui voient ta recherche et ton adresse IP). Avec ta propre clé, la recherche va directement à Google. La lecture se fait toujours dans le lecteur YouTube.

## Publier une vidéo

Si tu publies une vidéo, ton identifiant, ton mot de passe (une seule fois, pas enregistré) et la vidéo sont envoyés à l'instance PeerTube que tu as choisie, qui applique ses propres règles. Seraph n'en garde rien. Les mesures de vitesse de démarrage, le bilan de la semaine et les chiffres de l'entonnoir restent sur ton téléphone.

## Flux, connecteurs et thèmes sensibles

Les flux et connecteurs sont ajoutés par toi et enregistrés sur ton téléphone. Leurs serveurs voient ton adresse IP et les mots de tes thèmes. Seraph ne fournit aucune source adulte. Un thème ou un flux sensible (alcool, drogues, sexe, insultes, violence) demande une confirmation « 18 ans et plus » et reste caché des suggestions ; il est refusé aux mineurs déclarés. Le filtre « sans contenu IA » et les règles horaires fonctionnent sur ton téléphone, sans envoyer de données.

## Créateurs et sources ouvertes

Tu peux suivre une source publiée par un créateur (voir [FEEDS.md](FEEDS.md)). Ces sources sont hébergées par leur auteur, pas par Seraph : leur serveur voit ton adresse IP et les images qu'elles affichent viennent de leur hébergeur. L'appli prévient avant chaque ajout. Une liste de comptes vérifiés ([VERIFY.md](VERIFY.md)) est lue sur le site officiel de Seraph.

## Charte des créateurs

- Contenu utile et bienveillant : voyage, conseils, savoir-faire, bien-être, culture.
- Pas de harcèlement, de moquerie, de haine ni de polémique.
- Pas de promesse de guérison ni de conseil médical individuel : un conseil de santé reste général.
- Les partenariats et publicités sont signalés.
- Pas de photo de personnes sans leur accord.
- Les signalements sont examinés ; un badge peut être retiré à tout moment.

## Âge

Seraph est conçu pour les 16 ans et plus. Avant 16 ans, l'accord d'un parent ou tuteur est demandé à l'écran de licence (déclaration sur l'honneur, non vérifiable sans serveur). Pour les mineurs déclarés, le fil adapté reste désactivé.
