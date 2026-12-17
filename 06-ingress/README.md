# Lab 06: Ingress

**Goal:** expose several Services through one entry point, routing by URL path.

An **Ingress** is a set of HTTP routing rules. It does nothing on its own: an **Ingress controller** (here [Traefik](https://traefik.io/)) watches Ingress objects and configures itself as a reverse proxy.

The cluster from [lab 00](../00-setup) maps node port `30080` to `localhost:8080`, so we expose Traefik on that NodePort.

## Install the controller with Helm

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace \
  --set service.type=NodePort \
  --set ports.web.nodePort=30080
kubectl get pods -n traefik
```

(In PowerShell, put the command on one line or replace each trailing `\` with a backtick.)

## Route by path

```bash
kubectl apply -f 06-ingress/apps.yaml -f 06-ingress/ingress.yaml
kubectl get ingress colors
```

Open http://localhost:8080/blue and http://localhost:8080/green, or:

```bash
curl -s localhost:8080/blue | grep Name
curl -s localhost:8080/green | grep Name
curl -i localhost:8080/            # 404: no rule matches
```

The traffic path: your browser → `localhost:8080` → kind node port `30080` → Traefik Pod → `blue` or `green` Service → Pod.

### Try it yourself

Add a host-based rule: a second rule with `host: blue.localhost` (most browsers resolve `*.localhost` to your machine), then visit http://blue.localhost:8080.

## Cleanup

```bash
kubectl delete -f 06-ingress/
helm uninstall traefik -n traefik
```

## What you learned

- **Service** = layer 4 (TCP) inside the cluster; **Ingress** = layer 7 (HTTP) routing by host and path from outside.
- Ingress needs a controller; Helm installs one in a single command.
- The newer **Gateway API** (`Gateway`, `HTTPRoute`) is Ingress's successor with richer routing; Traefik supports both.
