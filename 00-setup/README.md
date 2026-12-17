# Lab 00: Create the cluster

**Goal:** a local multi-node Kubernetes cluster running in Docker.

[kind](https://kind.sigs.k8s.io/) ("Kubernetes in Docker") runs each Kubernetes node as a Docker container. It's the quickest way to get a real, disposable cluster on your laptop.

## Steps

```bash
kind create cluster --config 00-setup/kind-config.yaml
kubectl get nodes -o wide
```

You should see three nodes: `labs-control-plane`, `labs-worker` and `labs-worker2`. In Docker they're just containers:

```bash
docker ps --filter name=labs
```

kind also added a context to your kubeconfig and switched to it:

```bash
kubectl config get-contexts
kubectl config current-context      # kind-labs
```

Create a namespace for the labs and make it the default for this context, so you don't need `-n labs` on every command:

```bash
kubectl create namespace labs
kubectl config set-context --current --namespace=labs
```

## What you learned

- A **cluster** is a control plane (API server, scheduler, controllers, etcd) plus worker **nodes** that run your containers.
- `kubectl` talks to the API server named by the current **context**.
- **Namespaces** group objects and scope names, so two teams can each have a Service called `api`.

## Cleanup (at the very end)

```bash
kind delete cluster --name labs
```
