# Lab 05: Health checks and resources

**Goal:** see how probes control traffic and restarts, and what happens when a container exceeds its memory limit.

## Readiness: take a Pod out of rotation

```bash
kubectl apply -f 05-health-and-resources/deployment.yaml
kubectl get pods -l app=health-demo        # all 3 READY 1/1
kubectl get endpointslices -l kubernetes.io/service-name=health-demo
```

The whoami image lets you change what `/health` returns. Pick one Pod and tell it to report unhealthy:

```bash
kubectl port-forward pod/<one-health-demo-pod> 8081:80
# second terminal:
curl -X POST -d 500 http://localhost:8081/health
```

Within a few seconds:

```bash
kubectl get pods -l app=health-demo        # that Pod shows READY 0/1 but is still Running
kubectl get endpointslices -l kubernetes.io/service-name=health-demo   # its IP is gone
kubectl describe pod <that-pod>            # "Readiness probe failed: HTTP probe failed with statuscode: 500"
```

The Pod wasn't restarted; it just stopped getting traffic. Make it healthy again:

```bash
curl -X POST -d 200 http://localhost:8081/health
```

Readiness is what makes rolling updates safe: a new Pod only receives traffic once it says it's ready.

## Limits: the OOMKill

```bash
kubectl apply -f 05-health-and-resources/memory-hog.yaml
kubectl get pod memory-hog -w
```

You'll see `OOMKilled`, then `CrashLoopBackOff` as Kubernetes keeps restarting it with growing delays.

```bash
kubectl describe pod memory-hog    # Last State: Terminated, Reason: OOMKilled, Exit Code: 137
```

## Requests: scheduling

```bash
kubectl describe nodes | grep -A 8 "Allocated resources"
```

The scheduler adds up **requests** (not actual use) to decide where Pods fit. A Pod requesting more than any node has stays `Pending`. Try it:

```bash
kubectl run greedy --image=busybox:1.37 --restart=Never --overrides='{"spec":{"containers":[{"name":"greedy","image":"busybox:1.37","command":["sleep","3600"],"resources":{"requests":{"cpu":"64"}}}]}}'
kubectl describe pod greedy        # Events: 0/3 nodes are available: Insufficient cpu
```

## Cleanup

```bash
kubectl delete -f 05-health-and-resources/
kubectl delete pod greedy
```

## What you learned

| | Fails → | Use it for |
|---|---|---|
| **readinessProbe** | removed from Service endpoints | warming up, temporary overload, dependency down |
| **livenessProbe** | container restarted | deadlocks, a stuck process |
| **startupProbe** | liveness waits until it passes | slow starters such as the JVM |

- **Requests** decide placement; **limits** are enforced at runtime. Exceeding a memory limit means an OOMKill (exit code 137); exceeding a CPU limit means throttling.
