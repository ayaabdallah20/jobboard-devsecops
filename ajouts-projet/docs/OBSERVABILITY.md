# Observabilité — Métriques & Logs

L'observabilité repose sur la stack **Prometheus + Grafana + Loki**, déployée sur
le cluster Minikube.

| Outil | Rôle |
|-------|------|
| **Prometheus** | Collecte des métriques (CPU, mémoire, état des pods) |
| **Grafana** | Tableaux de bord de visualisation |
| **Loki + Promtail** | Collecte et centralisation des journaux des pods |

## Installation (résumé)
```bash
# Prometheus + Grafana
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace

# Loki + Promtail
helm repo add grafana https://grafana.github.io/helm-charts
helm install loki grafana/loki-stack -n monitoring --set promtail.enabled=true
```

## Accès
```bash
# Grafana (admin + mot de passe du secret monitoring-grafana)
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```
- **Métriques** : dashboards « Kubernetes / Compute Resources / Namespace (Pods) » (namespace `jobboard`).
- **Logs** : Grafana → Explore → source **Loki** → requête `{namespace="jobboard"}`.

Les journaux produits ne contiennent **ni secret ni donnée sensible** (après correction de la faille V6).
