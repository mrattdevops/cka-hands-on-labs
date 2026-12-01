# Lab 01-09 — A Multi-Container Pod

## Overview

Define two containers in one Pod: an NGINX frontend and a BusyBox observer process.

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
vim multi-con-pod.yaml
kubectl apply -f multi-con-pod.yaml
```

## Kubernetes Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: pod-multi-lab
  labels:
    run: web
spec:
  containers:
    - name: frontend
      image: ghcr.io/iximiuz/labs/nginx:alpine
    - name: observer
      image: busybox:1.37.0
      command: ["sh", "-c", "sleep 1h"]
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

A multi-container Pod runs multiple containers that share the Pod's network and storage context. This lab defines frontend and observer containers.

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
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)

---

[Back to CKA Labs](../../README.md)
