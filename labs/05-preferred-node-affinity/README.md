# Lab 05 — Preferred Node Affinity

[Back to lab index](../../README.md)

## Overview

Preferred node affinity influences scheduling scores without imposing a hard constraint. Weight 100 is the maximum individual preference weight, not a guarantee.

## Objectives

- Preferred Node Affinity.
- Verify the resulting resource state.

## Prerequisites

- A disposable Kubernetes cluster and configured `kubectl`.
- Permission to manage the resources used in this lab.
- A worker node named `node-01` (adjust for your cluster).
- Access to `ghcr.io/iximiuz/labs/nginx:alpine`.

## Implementation

Run from this lab directory. If the lab namespace already exists, skip its creation.

```bash
kubectl create namespace node-preference-lab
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
  namespace: node-preference-lab
spec:
  affinity:
    nodeAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        preference:
          matchExpressions:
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
kubectl get pods -n node-preference-lab -o wide
```

## Observed output

Original terminal output from the Notion notes (not a new execution).

```text
laborant@dev-machine:~$ kubectl get nodes --show-labels
node-01     Ready    <none>          7m8s    v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=node-01,kubernetes.io/os=linux,training.example.com/pool=frontend

laborant@dev-machine:~$ k get pod -n node-preference-lab
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          97s
```

The recorded output shows the Pod is Running but does not identify its assigned node. Use the wide output above to verify placement. Placement on a matching node is preferred, not guaranteed.

## Key takeaways

Preferred node affinity influences scheduling scores without imposing a hard constraint. Weight 100 is the maximum individual preference weight, not a guarantee.

## Cleanup

Run only in your disposable lab environment. Do not remove shared resources or labels needed by other workloads.

```bash
kubectl delete pod web -n node-preference-lab
# Only if this namespace was created for this lab and is no longer needed:
kubectl delete namespace node-preference-lab
# Only remove labels if they were added for this lab and are no longer needed:
kubectl label node node-01 training.example.com/pool-
```
