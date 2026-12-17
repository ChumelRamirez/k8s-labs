# Lab 03: Services and DNS

**Goal:** give a changing set of Pods one stable address, and see load balancing.

Pods come and go, and each gets a new IP. A **Service** is a stable name and virtual IP in front of all Pods matching a label selector.

Needs the Deployment from [lab 02](../02-deployments).

## Steps

```bash
kubectl apply -f 03-services/service.yaml
kubectl get svc whoami
kubectl get endpointslices -l kubernetes.io/service-name=whoami   # the Pod IPs behind it
```

Start a throwaway Pod with `curl` and call the Service by name:

```bash
kubectl run client --rm -it --image=curlimages/curl:8.17.0 --restart=Never -- sh
```

Inside that shell:

```sh
curl -s whoami | grep Hostname
curl -s whoami | grep Hostname
curl -s whoami | grep Hostname
curl -s whoami.labs.svc.cluster.local | grep Hostname   # the fully qualified name
exit
```

The hostname changes: requests are spread across the 3 Pods.

### Watch endpoints follow the Pods

```bash
kubectl scale deployment whoami --replicas=1
kubectl get endpointslices -l kubernetes.io/service-name=whoami
kubectl scale deployment whoami --replicas=3
```

### Reach it from your machine

```bash
kubectl port-forward svc/whoami 8080:80
```

## What you learned

- **ClusterIP** Services give in-cluster DNS: `<service>.<namespace>.svc.cluster.local`, or just `<service>` from the same namespace.
- A Service tracks Pods by **labels**, not by name or IP.
- Only **ready** Pods receive traffic (this matters in lab 05).
- Other types: `NodePort` (a port on every node, used in lab 06) and `LoadBalancer` (a cloud load balancer).
