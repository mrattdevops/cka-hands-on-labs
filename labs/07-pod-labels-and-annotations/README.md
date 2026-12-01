# Lab 01-03 — Pod Labels and Annotations

## Overview

Attach labels and annotations to a Pod through its metadata.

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
vim annotations-pod.yaml
kubectl apply -f annotations-pod.yaml
```

## Kubernetes Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: pod-metadata-lab
  labels:
    environment: training
    app: web
  annotations:
    owner: cka-student
spec:
  containers:
    - name: web
      image: ghcr.io/iximiuz/labs/nginx:alpine
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```

## Verification and Observed Output

```text
$ kubectl get pod -n pod-metadata-lab
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          3m39s
```

## Screenshot Notes\n\nNo images are included in this repository. Add your own screenshots here later if needed.\n\n## Key Takeaways

Labels are used to organize and select Kubernetes objects. Annotations store additional non-identifying metadata. The exported source contained two `labels` keys; this manifest combines their entries into one valid YAML mapping.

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
- [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Annotations](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)

---

[Back to CKA Labs](../../README.md)
