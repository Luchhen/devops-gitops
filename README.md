# DevOps Task – GitOps Repository

This repository holds only Kubernetes deployment configuration.
Argo CD watches it and keeps the cluster the same as this repository.

Full environment setup guide: [devops-infra](https://github.com/Luchhen/devops-infra).

## Files in this repo

| File | What it is |
| --- | --- |
| `environments/staging/values.yaml` | Staging settings for the app chart (image tag, host name) |
| `environments/production/values.yaml` | Production settings for the app chart (image tag, host name, HPA) |

The image tags are written by the CI/CD pipeline of `devops-app`.
