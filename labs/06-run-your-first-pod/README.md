# Lab 01-02 — Run Your First Pod

## Overview

Create a Pod directly with kubectl run and confirm that it reaches the Running state.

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
kubectl run web --image=ghcr.io/iximiuz/labs/nginx:alpine -n pod-lab --port=80
```

## Verification and Observed Output

```text
$ kubectl get pod -n pod-lab
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          45s
```

## Screenshot Notes\n\nNo images are included in this repository. Add your own screenshots here later if needed.\n\n## Key Takeaways

kubectl run can quickly create a Pod from the command line. The source notes show the Pod running in the pod-lab namespace.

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
