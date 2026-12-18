# Vérification des créateurs

La liste officielle est [`creators.json`](creators.json). L'appli la lit sur le site officiel et compare **l'adresse de la source** : un homonyme ne reçoit donc jamais le badge d'un autre.

## Deux badges
- **Compte vérifié** : la personne contrôle bien cette source et ce site ou ce profil (par exemple, elle y a publié un code que nous lui avons donné). Cela ne prouve pas son métier.
- **Profession vérifiée · {métier}** : en plus, un justificatif a été relu (ordre professionnel, diplôme, carte, registre officiel). Le champ `method` indique comment.

## Marche à suivre (relecteur)
1. Recevoir la demande par e-mail (nom, métier, adresse de la source, lien LinkedIn ou site), ou par une issue GitHub. **Aucun document dans une issue publique.**
2. Demander un code à publier sur le site ou le profil pour prouver le contrôle du compte.
3. Pour un badge métier : demander le justificatif par un canal privé, le regarder, **puis le supprimer**. Ne jamais le publier ni le recopier.
4. Ajouter l'entrée dans `creators.json` (`badge`: `account` ou `profession`, `label`, `method`, `feed`).
5. Retirer l'entrée en cas de signalement fondé ou de manquement à la charte.

Un badge n'est pas un avis médical, juridique ou financier : un conseil publié reste un conseil général.
