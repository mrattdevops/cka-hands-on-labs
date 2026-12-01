# Lab 01-08 — Taints and Tolerations

## Overview

Taint a node with NoSchedule and configure a Pod with a matching toleration.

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
kubectl taint node node-01 training.example.com/dedicated=training:NoSchedule
vim toleration-pod.yaml
kubectl apply -f toleration-pod.yaml
```

## Kubernetes Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: toleration-lab
  labels:
    run: web
spec:
  containers:
    - name: web
      image: ghcr.io/iximiuz/labs/nginx:alpine
  nodeSelector:
    training.example.com/pool: frontend
  tolerations:
    - key: training.example.com/dedicated
      operator: Equal
      value: training
      effect: NoSchedule
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```

## Verification

Use the following command to inspect the Pod after applying the manifest:

```bash
kubectl get pods -n <namespace> -o wide
```

Replace `<namespace>` with the namespace used in this lab. The exported notes did not include a text-based terminal output for this lab.

## Screenshot Notes\n\nNo images are included in this repository. Add your own screenshots here later if needed.\n\n## Key Takeaways

A NoSchedule taint prevents Pods without a matching toleration from being scheduled onto the tainted node. The Pod also uses nodeSelector to target the frontend pool.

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
- [Assigning Pods to Nodes](https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes/)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

---

[Back to CKA Labs](../../README.md)
