# Lab 01 — Create and Use a Namespace

[Back to lab index](../../README.md)

## Overview

Namespaces scope namespaced resources. Labels support selection and annotations store metadata.

## Objectives

- Create and Use a Namespace.
- Verify the resulting resource state.

## Prerequisites

- A disposable Kubernetes cluster and configured `kubectl`.
- Permission to manage the resources used in this lab.
- Access to `ghcr.io/iximiuz/labs/nginx:alpine`.

## Implementation

Run from this lab directory. If the lab namespace already exists, skip its creation.

```bash
kubectl create ns team-training
kubectl label ns team-training team=training
kubectl annotate ns team-training owner=cka-student
kubectl apply -f pod.yaml
```

## Kubernetes manifest

File: [`pod.yaml`](pod.yaml)

```yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: web
  name: web
  namespace: team-training
spec:
  containers:
  - image: ghcr.io/iximiuz/labs/nginx:alpine
    name: web
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```

## Verification

```bash
kubectl get namespaces
kubectl describe namespace team-training
kubectl get pods -n team-training -o wide
```

## Observed output

Original terminal output from the Notion notes (not a new execution).

```text
laborant@dev-machine:~$ k get ns
NAME              STATUS   AGE
default           Active   2m34s
kube-flannel      Active   2m30s
kube-node-lease   Active   2m34s
kube-public       Active   2m34s
kube-system       Active   2m34s
team-training     Active   14s

---

laborant@dev-machine:~$ k describe ns team-training
Name:         team-training
Labels:       kubernetes.io/metadata.name=team-training
              team=training
Annotations:  owner: cka-student
Status:       Active

No resource quota.

No LimitRange resource.

---

laborant@dev-machine:~$ k get pod -n team-training
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          21s
```

The recorded output shows the requested resources or labels.

## Key takeaways

Namespaces scope namespaced resources. Labels support selection and annotations store metadata.

## Cleanup

Run only in your disposable lab environment. Do not remove shared resources or labels needed by other workloads.

```bash
kubectl delete pod web -n team-training
# Only if this namespace was created for this lab and is no longer needed:
kubectl delete namespace team-training
```
