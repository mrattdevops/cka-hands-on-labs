# Lab 04 — Required Node Affinity

[Back to lab index](../../README.md)

## Overview

Required node affinity imposes a hard scheduling constraint. IgnoredDuringExecution means subsequent label changes do not themselves evict the Pod.

## Objectives

- Required Node Affinity.
- Verify the resulting resource state.

## Prerequisites

- A disposable Kubernetes cluster and configured `kubectl`.
- Permission to manage the resources used in this lab.
- A worker node named `node-01` (adjust for your cluster).
- Access to `ghcr.io/iximiuz/labs/nginx:alpine`.

## Implementation

Run from this lab directory. If the lab namespace already exists, skip its creation.

```bash
kubectl create namespace node-affinity-lab
kubectl label nodes node-01 training.example.com/pool=frontend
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
  namespace: node-affinity-lab
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: training.example.com/pool
            operator: In
            values:
            - frontend
  containers:
  - image: ghcr.io/iximiuz/labs/nginx:alpine
    name: web
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```

## Verification

```bash
kubectl get nodes --show-labels
kubectl get pods -n node-affinity-lab -o wide
```

## Observed output

Original terminal output from the Notion notes (not a new execution).

```text
laborant@dev-machine:~$ kubectl get nodes --show-labels
node-01     Ready    <none>          7m8s    v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=node-01,kubernetes.io/os=linux,training.example.com/pool=frontend

---
laborant@dev-machine:~$ kubectl get pod -n node-affinity-lab
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          3m21s
```

The recorded output shows the Pod is Running but does not identify its assigned node. Use the wide output above to verify placement.

## Key takeaways

Required node affinity imposes a hard scheduling constraint. IgnoredDuringExecution means subsequent label changes do not themselves evict the Pod.

## Cleanup

Run only in your disposable lab environment. Do not remove shared resources or labels needed by other workloads.

```bash
kubectl delete pod web -n node-affinity-lab
# Only if this namespace was created for this lab and is no longer needed:
kubectl delete namespace node-affinity-lab
# Only remove labels if they were added for this lab and are no longer needed:
kubectl label node node-01 training.example.com/pool-
```
