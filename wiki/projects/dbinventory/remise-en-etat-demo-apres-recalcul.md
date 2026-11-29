---
type: project
created: 2026-11-29
tags: [dbinventory, demo, fixtures, baseline]
related: ["[[schema-sous-migrate-sh]]", "[[_index]]"]
---

# Remise en état de DEMO après une recette qui recalcule

Une recette qui lance « Recompute Scoring » (page 70) laisse DEMO hors baseline.
Ce que la procédure suppose ne correspond pas à ce qui se passe.

## Pièges

- `fixtures/load_fixtures.sh` **n'efface pas** l'instantané du recalcul : la ligne
  `snapshot_date` du jour reste après rechargement, et `check_baseline.sh` diverge.
- Le recalcul n'écrit pas dans une table mais dans **sept** : `fact_scoring`, `fact_backup`,
  `fact_compliance`, `fact_config_parameter`, `fact_control_finding`, `fact_instance_backup`,
  `fact_storage_capacity`.
- Un compte que la recette désactive (`DBINVENTORY_ADMIN`, `active = 0`) se remet à la main :
  empreinte, sel et groupe `ADMIN` doivent rester intacts.

## Méthode

1. Remettre `active = 1` sur `DBINVENTORY_ADMIN` (une ligne).
2. `delete` des sept tables `fact_*` pour `snapshot_date` = jour du recalcul, en comptant
   d'abord les lignes visées, avec un `rollback` prévu si un nombre surprend.
3. `fixtures/load_fixtures.sh` (rejoue aussi `demo_security_accounts.sql`).
4. `fixtures/checks/T_*` puis `fixtures/check_baseline.sh` **sans `--capture`** : seul un écart
   expliqué justifie de recapturer (voir [[schema-sous-migrate-sh]] pour le rôle de
   `fixtures/checks/`).
