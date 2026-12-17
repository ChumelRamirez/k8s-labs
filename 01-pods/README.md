# Lab 01: Pods

**Goal:** run a container on Kubernetes, inspect it, and see why you rarely create Pods directly.

A **Pod** is the smallest thing Kubernetes runs: one or more containers that share a network address and storage.

## Steps

```bash
kubectl apply -f 01-pods/pod.yaml
kubectl get pods -o wide            # which node did it land on?
kubectl describe pod whoami         # events at the bottom: Scheduled, Pulling, Started
```

Talk to it through a temporary tunnel from your machine:

```bash
kubectl port-forward pod/whoami 8080:80
# in another terminal, or a browser: http://localhost:8080
```

The response's `Hostname` is the Pod name. Stop the port-forward with Ctrl+C.

Look inside:

```bash
kubectl logs whoami
kubectl exec whoami -- /whoami --help    # run a command in the container
```

Now delete it:

```bash
kubectl delete pod whoami
kubectl get pods
```

**It's gone for good.** Nothing recreates a bare Pod. If its node died, your app would be down. That's what the next lab fixes.

## What you learned

- `kubectl apply -f` sends a desired state to the cluster; Kubernetes works to make it real.
- `describe` and `logs` are your first debugging tools.
- Pods are disposable and are normally managed by a controller such as a Deployment.
