# Politique de blocage du pipeline CI/CD

Le pipeline GitHub Actions applique des contrôles de sécurité **bloquants** :
une détection grave fait échouer le pipeline et empêche la livraison.

| Étape | Outil | Bloquant ? | Critère de blocage |
|-------|-------|-----------|--------------------|
| Build & Tests | Python / Node | Oui | Échec de build |
| SAST | Semgrep | **Oui** | Toute détection (`--error`) |
| Secrets | Gitleaks | **Oui** | Secret détecté |
| Dépendances | Trivy (fs) | **Oui** | CVE CRITICAL/HIGH (`exit-code 1`) |
| Image | Trivy (image) | Informatif | Rapport des CVE de l'image |
| DAST | OWASP ZAP | Informatif | Rapport d'alertes (publié en artefact) |

## Règles exclues (triées)
Deux règles d'**infrastructure** (hors failles applicatives) sont exclues du SAST,
car ce sont des recommandations de durcissement et non des vulnérabilités du projet :
- `github-actions-mutable-action-tag` (épinglage des actions sur un SHA — noté en perspective)
- `nginx request-host-used` (reverse-proxy de laboratoire)

## Preuve
- **Avant correction** : Semgrep détecte 12 failles + Trivy 9 CVE → pipeline ROUGE.
- **Après correction** : code corrigé + dépendances à jour → pipeline VERT.
Les anciens runs rouges restent visibles dans l'historique GitHub Actions.
