# Kubernetes Labs

[![CI](https://github.com/ChumelRamirez/k8s-labs/actions/workflows/ci.yml/badge.svg)](https://github.com/ChumelRamirez/k8s-labs/actions/workflows/ci.yml)

Hands-on Kubernetes labs that run entirely on your laptop with [kind](https://kind.sigs.k8s.io/). Each lab is short, explains *why* as well as *how*, and ends with what you should have learned.

I wrote these while learning Kubernetes, to have a set of exercises I could repeat from scratch in a few minutes.

## Labs

| # | Lab | You'll learn |
|---|---|---|
| 00 | [Create the cluster](00-setup) | kind, nodes, contexts, namespaces |
| 01 | [Pods](01-pods) | `apply`, `describe`, `logs`, `exec`, `port-forward` |
| 02 | [Deployments](02-deployments) | self-healing, scaling, rolling updates, rollbacks |
| 03 | [Services and DNS](03-services) | stable names, load balancing, endpoints |
| 04 | [ConfigMaps and Secrets](04-config) | env vars vs. mounted files, what Secrets really protect |
| 05 | [Health checks and resources](05-health-and-resources) | readiness vs. liveness, requests vs. limits, OOMKilled |
| 06 | [Ingress](06-ingress) | HTTP routing, installing a controller with Helm |
| 07 | [StatefulSets and storage](07-statefulset-mongodb) | MongoDB with stable identity and persistent volumes |
| 08 | [Autoscaling](08-autoscaling) | metrics-server and the HorizontalPodAutoscaler |
| 09 | [Jobs, CronJobs and backups](09-jobs-and-backups) | scheduled `mongodump` backups and a tested restore |

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine on Linux)
- [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation), [kubectl](https://kubernetes.io/docs/tasks/tools/) and [Helm](https://helm.sh/docs/intro/install/)

Commands are written for Git Bash, WSL, macOS or Linux shells. Most work unchanged in PowerShell; where they don't, the lab says so.

## Quick start

```bash
git clone https://github.com/ChumelRamirez/k8s-labs.git
cd k8s-labs
kind create cluster --config 00-setup/kind-config.yaml
kubectl create namespace labs
kubectl config set-context --current --namespace=labs
```

Then work through the labs in order. Each one is independent enough to repeat on its own.

## Handy commands

```bash
kubectl get all                         # most objects in the namespace
kubectl get events --sort-by=.lastTimestamp
kubectl explain deployment.spec.strategy  # built-in docs for any field
kubectl get pod <name> -o yaml          # the full object, including status
```

## How this repo is tested

GitHub Actions validates every manifest against the Kubernetes API schemas with [kubeconform](https://github.com/yannh/kubeconform), then creates a real kind cluster and applies labs 02, 03, 04 and 07 to check that the Pods actually become ready and that MongoDB data survives a Pod restart.

## License

[MIT](LICENSE)
