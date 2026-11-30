---
type: project
created: 2026-11-29
tags: [dbinventory, demo, fixtures, baseline]
related: ["[[schema-sous-migrate-sh]]", "[[_index]]", "[[verifier-version-deployee-demo]]"]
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

## Garde-fou du bloc de suppression (`fixtures/README.md`)

Le bloc SQL qui supprime l'instantané d'un recalcul est collé à la main : un `define jour`
mal réglé sur la date du jeu détruirait le jeu lui-même.

- **Why :** la date du jeu n'est écrite nulle part en dur ; c'est la plus ancienne
  `snapshot_date` de `fact_scoring`. Le bloc la relit et refuse (`-20004`) si `jour` lui est égal.
- **Why :** si `fact_scoring` n'a qu'une date, aucun recalcul n'existe : seule la date du jeu
  y figure, donc refus aussi (`-20003`), sans rien supprimer.
- Un recalcul fait le même jour que le chargement du jeu est donc indiscernable du jeu : la
  procédure ne le traite pas, il faut recharger les fixtures sur un DEMO nettoyé.
- Piège SQLcl : un commentaire en fin de ligne `define` fait partie de la valeur ; garder le
  commentaire sur une ligne à part, au-dessus du `define`.

## Même symptôme sans recalcul : un ticket qui retire des lignes du jeu

Un ticket qui retire ou déplace des lignes du jeu de démo laisse aussi DEMO hors baseline,
alors que personne n'a recalculé.

- **Why :** `pkg_dbinv_scoring` écrit par `MERGE` sans jamais supprimer, et la date du jeu reste
  `2026-09-01` : après `load_fixtures.sh`, les findings d'anciennes lignes survivent et
  `check_baseline.sh` montre de faux écarts (vu au ticket sur le compte de collecte MSSQL).
- **Méthode :** avant `load_fixtures.sh`, supprimer `fact_scoring`, `fact_compliance` et
  `fact_control_finding` pour `snapshot_date = date '2026-09-01'`, puis relire le diff de
  `check_baseline.sh` ; ne recapturer qu'un écart expliqué.
- Ici la date visée est celle **du jeu** (l'inverse du bloc de suppression ci-dessus, qui
  protège cette date) : ne pas confondre les deux procédures.
