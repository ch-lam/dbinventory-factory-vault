---
type: project
created: 2026-11-29
tags: [dbinventory, plsql, oracle, migrate]
related: ["[[_index]]", "[[schema-sous-migrate-sh]]"]
---

# Pièges de compilation PL/SQL que ni le coder ni le reviewer ne voient

Voir [[_index]] et [[schema-sous-migrate-sh]]. Le socle d'identité (`pkg_dbinv_security`,
`T_006`) a eu deux tâches correctives, chacune pour une erreur qui n'apparaît qu'à la
compilation en base, donc au `migrate.sh` de DEMO.

## Ce qui ne compile pas
- **Fonction privée du body appelée dans un SQL** (`PLS-00231`) : calculer la valeur dans une
  variable locale avant la requête (cas de la normalisation des noms de compte).
- **`decode` dans une expression PL/SQL** (`PLS-00204`) : `decode` est SQL seulement. Pour
  comparer deux valeurs en tenant deux NULL pour égaux : `a = b or (a is null and b is null)`.

## Pourquoi ça passe la relecture
Le coder et le reviewer lisent le diff sans compiler. Le premier vrai compilateur est
`migrate.sh` sur DEMO (ou le `T__000` des objets invalides). Pour un package ou un contrôle
neuf, relire chaque `WHERE`/`SET` et chaque expression de condition avec ces deux règles,
puis compiler en DEMO avant de déclarer le travail prêt.
