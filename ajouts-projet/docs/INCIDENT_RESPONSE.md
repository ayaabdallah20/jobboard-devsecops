# Plan de réponse à incident

## Cycle en 6 phases (NIST / SANS)
1. **Préparation** — outils en place : Falco (runtime), journaux, pipeline, manifests versionnés.
2. **Détection & analyse** — sources : alerte Falco, journaux, échec de pipeline ; qualifier et classer la gravité.
3. **Confinement** — isoler le pod (scale 0 / NetworkPolicy), bloquer l'IP, préserver les preuves.
4. **Éradication** — corriger la cause racine (correctif de la faille), rotation des secrets compromis.
5. **Rétablissement** — redéployer une image saine, surveiller, confirmer le pipeline au vert.
6. **Retour d'expérience** — post-mortem, améliorations (nouvelle règle Falco / test).

## Classification
| Niveau | Exemple |
|--------|---------|
| Critique | Secret JWT fuité, prise de contrôle admin |
| Élevé | Injection SQL exploitée, intrusion détectée par Falco |
| Moyen | Force brute bloquée par la limitation d'essais |
| Faible | En-tête de sécurité manquant (alerte ZAP) |

## Réponse automatisée (SOAR)
En plus de la détection, **Falco Talon** applique une réponse automatique :
sur une intrusion détectée (shell dans un conteneur `jobboard`), le pod compromis
est **terminé automatiquement** et Kubernetes en recrée un sain.
Voir `docs/INNOVATION_FALCO_TALON.md`.
