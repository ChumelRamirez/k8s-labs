# Lab 02: Deployments

**Goal:** keep a number of Pods running, scale them, and roll out a new version with zero downtime.

A **Deployment** manages a **ReplicaSet**, which keeps N identical Pods alive. You describe what you want, and controllers keep fixing reality to match.

## Steps

```bash
kubectl apply -f 02-deployments/deployment.yaml
kubectl get deploy,rs,pods -o wide
```

### Self-healing

Delete a Pod and watch a replacement appear immediately:

```bash
kubectl get pods -w          # leave this running in a second terminal
kubectl delete pod <one-of-the-whoami-pods>
```

### Scaling

```bash
kubectl scale deployment whoami --replicas=5
kubectl get pods -o wide     # spread across both workers
kubectl scale deployment whoami --replicas=3
```

### Rolling update

Change the image to a newer version and watch Pods get replaced one at a time:

```bash
kubectl set image deployment/whoami whoami=traefik/whoami:v1.12.0
kubectl rollout status deployment/whoami
kubectl get rs               # the old ReplicaSet is scaled to 0, not deleted
kubectl rollout history deployment/whoami
```

### Rollback

```bash
kubectl rollout undo deployment/whoami
kubectl get deploy whoami -o jsonpath='{.spec.template.spec.containers[0].image}'
```

Back on `v1.11.0`.

> `kubectl set image` is great for learning, but in real projects you change the YAML and `apply` it again, so Git stays the source of truth.

## What you learned

- **Desired state + reconciliation:** you declare "3 replicas", controllers make it so.
- **Labels and selectors** connect a Deployment to its Pods.
- `maxUnavailable: 0` and `maxSurge: 1` give zero-downtime rolling updates.
- Every rollout keeps the previous ReplicaSet around, which makes `rollout undo` instant.
