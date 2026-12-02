---
type: index
created: 2026-11-21
tags: [dbinventory, apex]
related: ["[[bash-tableaux-vides-set-u]]", "[[plsql-pieges-de-compilation]]", "[[schema-sous-migrate-sh]]", "[[prerequis-application-110]]", "[[decisions-derogations-session-apex]]", "[[remise-en-etat-demo-apres-recalcul]]", "[[verifier-version-deployee-demo]]", "[[sonde-lecture-collecte-oracle]]"]
---

# Projet dbinventory

Workspace APEX `DBINVENTORY` : application id 110 et schéma `DBINVENTORY`.

- [[schema-sous-migrate-sh]] : V__ / R__ / T__, pourquoi le découpage et le piège du tiret bas.
- [[prerequis-application-110]] : `DBMS_CRYPTO` et id 110.
- [[plsql-pieges-de-compilation]] : PLS-00231 et PLS-00204, erreurs vues seulement à la compilation.
- [[decisions-derogations-session-apex]] : décisions sur dérogation réservées à la session APEX RSSI/DPO.
- [[remise-en-etat-demo-apres-recalcul]] : le recalcul écrit dans 7 tables fact_*, et un jeu amputé laisse des findings périmés ; load_fixtures.sh n'efface ni l'un ni l'autre.
- [[verifier-version-deployee-demo]] : last_updated_on vide après import, preuve de version par md5 des CSS.
- [[sonde-lecture-collecte-oracle]] : sonde de lecture en SQL dynamique, ordre ALTER SESSION / SERVEROUTPUT, sonde muette.
- Transverse : [[timon-roles-et-dependances]], [[bash-tableaux-vides-set-u]] (scripts livrés, bash 4.2).
