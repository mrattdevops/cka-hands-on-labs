# CKA Hands-on Labs

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![kubectl](https://img.shields.io/badge/CLI-kubectl-326CE5) ![Labs](https://img.shields.io/badge/Labs-5-blue)

A practical collection of Kubernetes labs for Certified Kubernetes Administrator (CKA) preparation, documenting commands, declarative manifests, and observed terminal results.

## Lab index

| Lab | Topic | Evidence |
| --- | --- | --- |
| 01 | [Create and Use a Namespace](labs/01-namespaces/README.md) | Recorded |
| 02 | [Label a Worker Node](labs/02-node-labeling/README.md) | Recorded |
| 03 | [Schedule a Pod with nodeSelector](labs/03-node-selector/README.md) | Recorded |
| 04 | [Required Node Affinity](labs/04-required-node-affinity/README.md) | Recorded |
| 05 | [Preferred Node Affinity](labs/05-preferred-node-affinity/README.md) | Recorded |

## Getting started

Use a disposable Kubernetes cluster with `kubectl` configured. Check your context before making changes:

```bash
kubectl config current-context
kubectl get nodes
```

Open a lab from the index, follow its implementation steps, and compare your results with the recorded output. Run cleanup only when resources are no longer needed.

## Concepts covered

- Namespace management, labels, and annotations
- Worker node labeling
- Pod scheduling using node selectors
- Hard and soft node affinity constraints

## Scheduling comparison

| Mechanism | Constraint | Behavior |
| --- | --- | --- |
| `nodeSelector` | Hard | Requires matching labels |
| Required node affinity | Hard | Requires matching expressions |
| Preferred node affinity | Soft | Favors matching nodes |

## References

- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
