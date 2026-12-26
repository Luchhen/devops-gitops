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
| `environments/staging/values.yaml` | Staging settings for the app chart (image tag, host name) |
| `environments/production/values.yaml` | Production settings for the app chart (image tag, host name, HPA) |

The image tags are written by the CI/CD pipeline of `devops-app`.
