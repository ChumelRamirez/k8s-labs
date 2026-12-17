# Lab 04: ConfigMaps and Secrets

**Goal:** keep configuration out of the image and inject it at runtime.

The same image should run in dev and production; only the configuration changes. **ConfigMaps** hold plain settings, **Secrets** hold sensitive values. Both can become environment variables or files.

## Steps

```bash
kubectl apply -f 04-config/
kubectl logs config-demo
```

You'll see the greeting and key as env vars, and the JSON file read from the mounted volume.

Look at how the Secret is stored:

```bash
kubectl get secret app-secret -o yaml                 # API_KEY is base64
kubectl get secret app-secret -o jsonpath='{.data.API_KEY}'
```

Decode it (Git Bash/WSL: `| base64 -d`; PowerShell: `[Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("<value>"))`). Base64 is encoding, not encryption, so treat access to Secrets carefully.

### Updates: env vars vs. files

```bash
kubectl edit configmap app-config      # change darkMode to false and GREETING to something else
```

Wait about a minute, then:

```bash
kubectl exec config-demo -- cat /etc/app/settings.json   # updated
kubectl exec config-demo -- printenv GREETING             # NOT updated
```

Mounted files are refreshed by the kubelet; environment variables are fixed when the container starts. Deployments are usually restarted on config changes (`kubectl rollout restart`, or a checksum annotation in Helm).

Create a Secret without a YAML file, which keeps it out of Git:

```bash
kubectl create secret generic db-credentials --from-literal=username=app --from-literal=password=s3cret
```

## Cleanup

```bash
kubectl delete -f 04-config/
kubectl delete secret db-credentials
```

## What you learned

- Config injected as **env vars** or **mounted files**.
- Secrets are base64, not encrypted: protect them with RBAC and keep them out of Git.
- Env vars don't update in a running container; mounted ConfigMaps do.
