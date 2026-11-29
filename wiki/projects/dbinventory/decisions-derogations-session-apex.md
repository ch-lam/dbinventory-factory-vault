---
type: project
created: 2026-11-29
tags: [dbinventory, apex, rbac, derogations]
related: ["[[_index]]", "[[schema-sous-migrate-sh]]", "[[plsql-pieges-de-compilation]]"]
---

# Décisions sur les dérogations : session APEX obligatoire

`approve`, `reject` et `revoke_exception` de `pkg_dbinv_exception` ne s'exécutent que dans une
session APEX de l'application, pour un utilisateur qui passe `Can Decide Derogation` (rôles
RSSI, DPO). Sinon : ORA-20028.

## Pourquoi
- Avant #9, `approve` prenait `p_approver` : saisir un autre nom suffisait à contourner la règle
  « pas d'auto-approbation » (ORA-20024). L'approbateur est désormais `APP_USER` de la session,
  jamais un paramètre.
- Hors session APEX il n'y a ni utilisateur ni rôle à vérifier : refuser plutôt que faire
  confiance à l'appelant. Le droit est testé par `apex_authorization.is_authorized`, donc par
  le schéma d'autorisation de l'application (voir [[timon-roles-et-dependances]] pour les rôles).

## Conséquences à connaître
- Un script SQLcl, une fixture ou un test ne peut plus approuver ni rejeter une dérogation en
  appelant le package. Pour une recette, passer par l'application dans le navigateur avec un
  compte RSSI/DPO différent de l'auteur, ou poser l'état directement dans une fixture.
- Un rôle accordé après la connexion ne compte qu'à la connexion suivante : un « refusé »
  inattendu en recette vient souvent de là.
- Toute signature qui avait `p_approver` est cassée : chercher les appels nommés.
