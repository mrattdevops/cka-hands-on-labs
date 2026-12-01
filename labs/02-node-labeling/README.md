# Lab 02 — Label a Worker Node

[Back to lab index](../../README.md)

## Overview

Node labels describe node attributes and can be used by scheduling constraints.

## Objectives

- Label a Worker Node.
- Verify the resulting resource state.

## Prerequisites

- A disposable Kubernetes cluster and configured `kubectl`.
- Permission to manage the resources used in this lab.
- A worker node named `node-01` (adjust for your cluster).

## Implementation

Run from this lab directory. If the lab namespace already exists, skip its creation.

```bash
kubectl label nodes node-01 training.example.com/pool=frontend
kubectl label nodes node-01 training.example.com/environment=training
```

## Verification

```bash
kubectl get nodes --show-labels
```

## Observed output

Original terminal output from the Notion notes (not a new execution).

```text
laborant@dev-machine:~$ kubectl get nodes --show-labels
NAME        STATUS   ROLES           AGE   VERSION   LABELS
cplane-01   Ready    control-plane   10m   v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=cplane-01,kubernetes.io/os=linux,node-role.kubernetes.io/control-plane=,node.kubernetes.io/exclude-from-external-load-balancers=
node-01     Ready    <none>          10m   v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=node-01,kubernetes.io/os=linux,training.example.com/environment=training,training.example.com/pool=frontend
node-02     Ready    <none>          10m   v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=node-02,kubernetes.io/os=linux
```

The recorded output shows the requested resources or labels.

## Key takeaways

Node labels describe node attributes and can be used by scheduling constraints.

## Cleanup

Run only in your disposable lab environment. Do not remove shared resources or labels needed by other workloads.

```bash
# Only remove labels if they were added for this lab and are no longer needed:
kubectl label node node-01 training.example.com/pool-
kubectl label node node-01 training.example.com/environment-
```
