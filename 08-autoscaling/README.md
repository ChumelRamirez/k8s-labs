# Lab 08: Horizontal Pod Autoscaling

**Goal:** have Kubernetes add and remove Pods automatically based on CPU load.

The **HorizontalPodAutoscaler** (HPA) reads CPU usage from **metrics-server** and changes a Deployment's `replicas` to keep average usage near a target.

## Install metrics-server

kind's kubelets use self-signed certificates, so metrics-server needs `--kubelet-insecure-tls` (fine locally, never in production):

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment metrics-server -n kube-system
kubectl top nodes        # works after ~30 seconds
```

## Deploy the app and the autoscaler

```bash
kubectl apply -f 08-autoscaling/php-apache.yaml
kubectl get hpa php-apache -w            # TARGETS: cpu: 0%/50%, REPLICAS: 1
```

## Generate load

In a second terminal:

```bash
kubectl run load-generator --rm -it --image=busybox:1.37 --restart=Never -- \
  sh -c "while true; do wget -q -O- http://php-apache > /dev/null; done"
```

Watch the first terminal: CPU climbs past 50%, and within a minute or two `REPLICAS` grows (2, 4, ...) until the average falls back near the target.

```bash
kubectl get pods -l app=php-apache
kubectl top pods
```

Stop the load generator with Ctrl+C. Scale-down is deliberately slow (5 minute stabilization window by default) to avoid flapping.

## Cleanup

```bash
kubectl delete -f 08-autoscaling/php-apache.yaml
```

## What you learned

- HPA math: `desired = ceil(current × currentUsage / target)`.
- Utilization is measured against **requests**, so autoscaling needs requests set.
- Scale-up is fast and scale-down is slow on purpose.
