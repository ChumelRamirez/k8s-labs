# Lab 09: Jobs, CronJobs and a real backup

**Goal:** run tasks that finish, on demand and on a schedule, by backing up the MongoDB from lab 07.

Deployments run forever. A **Job** runs until its Pods succeed. A **CronJob** creates Jobs on a schedule.

## A simple Job

```bash
kubectl apply -f 09-jobs-and-backups/job.yaml
kubectl get pods -l job-name=countdown -w      # three Pods, one after another, each Completed
kubectl logs -l job-name=countdown
kubectl get job countdown                      # COMPLETIONS 3/3
```

## Scheduled MongoDB backups

Needs MongoDB from [lab 07](../07-statefulset-mongodb) running, with some data in the `labs` database.

```bash
kubectl apply -f 09-jobs-and-backups/backup-cronjob.yaml
kubectl get cronjob mongo-backup
```

Don't want to wait 2 minutes? Trigger a run now from the CronJob's template:

```bash
kubectl create job manual-backup --from=cronjob/mongo-backup
kubectl logs job/manual-backup -f
```

After a few scheduled runs:

```bash
kubectl get jobs                 # history is capped at 3 successful runs
```

### Restore a backup

Break something, then restore:

```bash
kubectl exec -it mongo-0 -- mongosh labs --eval 'db.notes.drop()'
```

Run a one-off Pod that mounts the backup volume and restores the newest archive:

```bash
kubectl apply -f - <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: restore
spec:
  restartPolicy: Never
  containers:
    - name: restore
      image: mongo:8.0
      command: ["sh", "-c", "f=$(ls -1t /backups/*.archive.gz | head -1); echo restoring $f; mongorestore --uri=mongodb://mongo-0.mongo:27017 --archive=$f --gzip"]
      volumeMounts: [{ name: backups, mountPath: /backups }]
  volumes:
    - name: backups
      persistentVolumeClaim: { claimName: mongo-backups }
YAML
kubectl logs restore -f
kubectl exec -it mongo-0 -- mongosh labs --eval 'db.notes.find()'    # back
```

(That heredoc works in Git Bash or WSL. In PowerShell, save the YAML to a file and `kubectl apply -f` it.)

## Cleanup

```bash
kubectl delete -f 09-jobs-and-backups/
kubectl delete job manual-backup
kubectl delete pod restore
```

## What you learned

- **Job**: run to completion with retries (`backoffLimit`), optionally many Pods (`completions`, `parallelism`).
- **CronJob**: Jobs on a cron schedule; `concurrencyPolicy` prevents overlapping runs.
- `kubectl create job --from=cronjob/...` runs a scheduled job immediately, handy for testing.
- A backup you haven't restored is only a hope: test restores too.
