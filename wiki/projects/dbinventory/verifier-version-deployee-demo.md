---
type: project
created: 2026-11-29
tags: [dbinventory, demo, deploiement, recette]
related: ["[[_index]]", "[[prerequis-application-110]]"]
---

# Prouver qu'un import en DEMO porte la bonne version

Après `apex import` de l'application 110, `apex_applications.last_updated_on` est **vide** en
DEMO : on ne peut pas s'en servir comme date d'import pour la recette (voir
[[prerequis-application-110]] pour le contexte de l'application).

## Méthode qui marche

- **Why :** les fichiers CSS de l'application (`dbinv-palette.css`, `coverage.css`, `nis2.css`)
  sont servis tels quels par l'application ; leur `md5` comparé à celui du dépôt prouve que
  l'import a bien porté le SHA déployé, sans dépendre d'une colonne vide.
- Compléter par `apex/dbinventory/bin/post_import.sh` (contrôles du bloc `storage`) et
  `migrate.sh --dry-run` (rien en attente).
- Une info-bulle ou un libellé rendu avec `&#183;` ou `&amp;` visibles dans le navigateur révèle
  un double échappement (voir « Échappement dans un HTML Expression » dans `AGENTS.md`).
