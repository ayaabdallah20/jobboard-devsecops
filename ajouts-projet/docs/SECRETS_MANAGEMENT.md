# Gestion des secrets

## Principes
- **Aucun secret réel** dans le dépôt : uniquement des valeurs fictives.
- Les secrets d'exécution sont injectés par **variables d'environnement**
  (fichier `.env` local non versionné ; `.env.example` documente les clés).
- Sur Kubernetes, les secrets sont stockés dans un objet **Secret**
  (`k8s/secret.example.yaml` est le modèle, sans valeur réelle).
- **Gitleaks** s'exécute dans le pipeline pour empêcher l'introduction de secrets.

## Procédure de rotation (secret fictif exposé)
En cas de secret exposé (ex. `JWT_SECRET`), l'ordre des opérations est :
1. **Révoquer / remplacer** le secret d'abord (générer une nouvelle valeur).
2. **Redéployer** avec la nouvelle valeur (via le Secret Kubernetes / variables).
3. **Vérifier** que le scanner (Gitleaks / Semgrep) ne détecte plus le secret.

## Correction de la faille V6
Dans la version corrigée : `JWT_SECRET` et les identifiants viennent de
l'environnement (`os.getenv`), le mode debug est désactivé, l'endpoint
`/api/debug/config` est supprimé.
