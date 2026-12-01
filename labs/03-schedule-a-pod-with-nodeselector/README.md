# Lab 03 — Schedule a Pod with nodeSelector

## Overview

Use nodeSelector to constrain a Pod to nodes carrying a matching label.

## Objectives

- Understand the Kubernetes resource or scheduling behavior covered in this lab.
- Apply the configuration using `kubectl` or a Kubernetes manifest.
- Verify the resulting resource state.

## Prerequisites

- Access to a working Kubernetes cluster.
- `kubectl` configured to communicate with the cluster.
- Ensure the namespace referenced by this lab exists before applying the manifest. The original notes do not show namespace-creation commands for every lab.\n
## Implementation

```bash
kubectl label nodes node-01 training.example.com/pool=frontend
```

## Kubernetes Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: node-selector-lab
  labels:
    run: web
spec:
  nodeSelector:
    training.example.com/pool: frontend
  containers:
    - name: web
      image: ghcr.io/iximiuz/labs/nginx:alpine
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```

## Verification and Observed Output

```text
$ kubectl get nodes --show-labels
node-01     Ready    <none>          10m   v1.37.1   ... training.example.com/pool=frontend

$ kubectl get pod -n node-selector-lab
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          5m33s
```

## Key Takeaways

nodeSelector is a simple, hard scheduling constraint: the Pod can only be scheduled onto a node that matches every specified label.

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
