# Lab 07: StatefulSets and persistent storage (MongoDB)

**Goal:** run a database on Kubernetes and prove its data survives the Pod.

Deployments treat Pods as interchangeable. Databases aren't: each instance needs a **stable name** and **its own disk**. That's what a **StatefulSet** provides.

## Steps

```bash
kubectl apply -f 07-statefulset-mongodb/mongodb.yaml
kubectl get pods -l app=mongo -w        # mongo-0 (not a random suffix)
kubectl get pvc                          # data-mongo-0, Bound
kubectl get pv                           # the volume kind's local-path provisioner created
```

### Write some data

```bash
kubectl exec -it mongo-0 -- mongosh labs --eval 'db.notes.insertOne({text: "I survive restarts", at: new Date()})'
kubectl exec -it mongo-0 -- mongosh labs --eval 'db.notes.find()'
```

### Kill the Pod

```bash
kubectl delete pod mongo-0
kubectl get pods -l app=mongo -w        # comes back with the SAME name
kubectl exec -it mongo-0 -- mongosh labs --eval 'db.notes.find()'
```

The note is still there: the new Pod re-attached the same PersistentVolumeClaim.

### Connect from another Pod by its stable DNS name

```bash
kubectl run mongo-client --rm -it --image=mongo:8.0 --restart=Never -- \
  mongosh "mongodb://mongo-0.mongo:27017/labs" --eval 'db.notes.countDocuments()'
```

### Connect Compass from your machine

```bash
kubectl port-forward pod/mongo-0 27018:27017
```

Connect MongoDB Compass to `mongodb://localhost:27018` (27018 so it doesn't clash with a local MongoDB on 27017).

### Even deleting the StatefulSet keeps the data

```bash
kubectl delete statefulset mongo
kubectl get pvc                          # still there
kubectl apply -f 07-statefulset-mongodb/mongodb.yaml
kubectl exec -it mongo-0 -- mongosh labs --eval 'db.notes.find()'   # still there
```

## Cleanup

Keep MongoDB running if you're doing [lab 09](../09-jobs-and-backups). Otherwise:

```bash
kubectl delete -f 07-statefulset-mongodb/
kubectl delete pvc data-mongo-0          # this is what actually deletes the data
```

## What you learned

- **StatefulSet** Pods get ordered, stable names (`mongo-0`, `mongo-1`, ...) and are recreated with the same identity.
- **volumeClaimTemplates** give each Pod its own **PersistentVolumeClaim**, bound to a **PersistentVolume** by a **StorageClass**.
- A **headless Service** gives per-Pod DNS names, which databases use to find each other.
- Production MongoDB would use a 3-member replica set with authentication (often via an operator); this lab keeps it to one member to focus on the storage concepts.
