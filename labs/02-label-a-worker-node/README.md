# Lab 02 — Label a Worker Node

## Overview

Add custom labels to a worker node so workloads can select or identify it.

## Objectives

- Understand the Kubernetes resource or scheduling behavior covered in this lab.
- Apply the configuration using `kubectl` or a Kubernetes manifest.
- Verify the resulting resource state.

## Prerequisites

- Access to a working Kubernetes cluster.
- `kubectl` configured to communicate with the cluster.

## Implementation

```bash
kubectl label nodes node-01 training.example.com/pool=frontend
kubectl label nodes node-01 training.example.com/environment=training
```

## Verification and Observed Output

```text
$ kubectl get nodes --show-labels
NAME        STATUS   ROLES           AGE   VERSION   LABELS
cplane-01   Ready    control-plane   10m   v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=cplane-01,kubernetes.io/os=linux,node-role.kubernetes.io/control-plane=,node.kubernetes.io/exclude-from-external-load-balancers=
node-01     Ready    <none>          10m   v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=node-01,kubernetes.io/os=linux,training.example.com/environment=training,training.example.com/pool=frontend
node-02     Ready    <none>          10m   v1.37.1   beta.kubernetes.io/arch=amd64,beta.kubernetes.io/os=linux,kubernetes.io/arch=amd64,kubernetes.io/hostname=node-02,kubernetes.io/os=linux
```

## Key Takeaways

Node labels provide metadata that can be used by scheduling constraints such as nodeSelector and node affinity.

## Cleanup

Delete the resources created by this lab when they are no longer needed:

```bash
kubectl delete pod web -n <namespace> --ignore-not-found
```

Replace `<namespace>` with the namespace used in this lab. For the node-labeling and taint labs, remove lab-specific node metadata only if it is no longer required:

```bash
kubectl label node node-01 training.example.com/pool-
kubectl label node node-01 training.example.com/environment-
kubectl taint node node-01 training.example.com/dedicated-
```

## References

- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

[Back to CKA Labs](../../README.md)
