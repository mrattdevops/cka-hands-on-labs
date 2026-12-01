# Lab 01 — Create and Use a Namespace

## Overview

Create a namespace, add a label and annotation, and run a Pod inside that namespace.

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
kubectl create ns team-training
kubectl label ns team-training team=training
kubectl annotate ns team-training owner=cka-student
```

## Kubernetes Manifest

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: team-training
  labels:
    run: web
spec:
  containers:
    - name: web
      image: ghcr.io/iximiuz/labs/nginx:alpine
  dnsPolicy: ClusterFirst
  restartPolicy: Always
```

## Verification and Observed Output

```text
$ kubectl get ns
NAME              STATUS   AGE
default           Active   2m34s
kube-flannel      Active   2m30s
kube-node-lease   Active   2m34s
kube-public       Active   2m34s
kube-system       Active   2m34s
team-training     Active   14s

$ kubectl describe ns team-training
Name:         team-training
Labels:       kubernetes.io/metadata.name=team-training
              team=training
Annotations:  owner: cka-student
Status:       Active

No resource quota.
No LimitRange resource.

$ kubectl get pod -n team-training
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          21s
```

## Key Takeaways

Namespace management, namespace metadata, and namespaced workloads.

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
