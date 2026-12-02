---
type: project
created: 2026-12-02
tags: [dbinventory, oracle, collecte, sqlcl]
related: ["[[_index]]", "[[bash-tableaux-vides-set-u]]"]
---

# Sonde de lecture des scripts de collecte Oracle

Les droits de `MONITORING` / `C##MONITORING` sont dans `AGENTS.md` du dépôt. Ici, ce que le code ne dit pas.

- **Pourquoi une sonde en SQL dynamique** : un test par `ALL_VIEWS` ment sous `SELECT ANY DICTIONARY` (la vue est visible sans droit réel de lecture). Seule la lecture tentée (`EXECUTE IMMEDIATE`, interception de -942 / -1031) est fiable.
- **Piège de la sonde muette** : dans `read_probe`, `ALTER SESSION SET CONTAINER` doit venir **avant** `SET SERVEROUTPUT ON`. Dans l'ordre inverse, la première version de la sonde ne rendait aucune ligne `PROBE:` sur une session changée de conteneur. Le script prenait alors la sonde pour un échec de connexion (code 2) sans rien consigner. Désormais `read_ok` écrit « sonde de lecture sans réponse » dans `error_db.lst`.
- **Pas de `SQLERRM` dans la sonde** : `sql_run` relève tout `ORA-` en début de ligne comme erreur de collecte, la sonde n'imprime donc que `PROBE:OK` ou `PROBE:NO:<user>`.
- **Réflexe de recette** : tester aussi sur une non-CDB avec le compte `MONITORING` seul. `C##MONITORING` en CDB passe toujours et masque le défaut.

Voir aussi [[bash-tableaux-vides-set-u]] pour les contraintes bash des scripts livrés.
