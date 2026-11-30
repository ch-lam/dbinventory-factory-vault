---
type: topic
created: 2026-12-01
tags: [bash, set-u, portabilite, scripts]
related: ["[[schema-sous-migrate-sh]]", "[[_index]]"]
---

# Tableaux vides sous `set -u` : bash 4.2

Un script livré à un humain tourne sur **sa** version de bash, pas celle de la factory. Le banc `bench_chl_monitoring.sh` (#19) vise des serveurs de collecte en bash 4.2 (RHEL/OL 7-8).

**Piège** : sous `set -u`, `"${T[@]}"` sur un tableau **vide** donne `unbound variable` en bash < 4.4. Le même script passe sur la factory (bash récent) : la recette sur DEV/DEMO ne le voit pas.

**Règle** : tout tableau susceptible d'être vide (options facultatives : port, options du plugin) s'étend en `${T[@]+"${T[@]}"}`. Une extension nue n'est sûre que si le tableau a au moins un élément (`PLUGIN_RUN`, toujours rempli).

Why : l'erreur n'apparaît que chez l'utilisateur final, sur la cible. Le test `test/run_bench_test.sh` (scénario 11) garde donc un grep qui refuse toute extension `"${T[@]}"` sans cette forme, et le mode d'emploi annonce « bash 4.2 ou plus ». À reproduire pour un nouveau script livré hors factory.

Voir aussi [[schema-sous-migrate-sh]] pour les autres scripts portables du dépôt.
