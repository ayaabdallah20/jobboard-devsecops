# Observabilité — Prometheus, Grafana, Loki

Déploiement de l'observabilité sur le cluster Minikube. Voir aussi
`docs/OBSERVABILITY.md` pour le détail et les requêtes.

## Installation
```bash
# 1) Prometheus + Grafana
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

# 2) Loki + Promtail (logs centralisés)
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install loki grafana/loki-stack -n monitoring \
  --set promtail.enabled=true --set loki.persistence.enabled=false
```

## Accès à Grafana
```bash
kubectl -n monitoring get secret monitoring-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d ; echo
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
# http://localhost:3000  (admin / mot de passe ci-dessus)
```

## Source de données Loki (dans Grafana)
Connections -> Data sources -> Loki -> URL: `http://loki:3100` -> Save & test.
Explore -> Loki -> `{namespace="jobboard"}`.
