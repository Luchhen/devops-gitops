# DevOps Task – GitOps Repository

This repository holds only Kubernetes deployment configuration.
Argo CD watches it and keeps the cluster the same as this repository.

Full environment setup guide: [devops-infra](https://github.com/Luchhen/devops-infra).

## Files in this repo

| File | What it is |
| --- | --- |
| `argocd/root.yaml` | Root Argo CD application (app of apps). Applied once; it creates all apps in `argocd/apps/` |
| `argocd/apps/app-staging.yaml` | Argo CD application: the app in namespace `staging` |
| `argocd/apps/app-production.yaml` | Argo CD application: the app in namespace `production` |
| `argocd/apps/monitoring-prometheus.yaml` | Argo CD application: Prometheus (metrics) + Grafana (dashboards) |
| `argocd/apps/monitoring-loki.yaml` | Argo CD application: Loki (log storage) |
| `argocd/apps/monitoring-alloy.yaml` | Argo CD application: Alloy (collects pod logs, app log files and app metrics) |
| `environments/staging/values.yaml` | Staging settings for the app chart (image tag, host name) |
| `environments/production/values.yaml` | Production settings for the app chart (image tag, host name, HPA) |
| `monitoring/prometheus-values.yaml` | Settings for Prometheus + Grafana (Grafana address, Loki data source) |
| `monitoring/loki-values.yaml` | Settings for Loki (one pod, local disk) |
| `monitoring/alloy-values.yaml` | Alloy settings: what to collect and where to send it |

The image tags are written by the CI/CD pipeline of `devops-app`.
