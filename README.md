# CKA Hands-on Labs

> Practical Kubernetes labs, command-line exercises, manifests, and verification notes for Certified Kubernetes Administrator (CKA) preparation.

This repository organizes hands-on notes exported from Notion into individual GitHub-friendly lab guides. Each lab has its own README with the objective, commands, manifest (where applicable), verification notes, and references.

**Images are intentionally excluded.** Add your own screenshots later wherever they are useful.

## Lab Index

| # | Lab | Topics |
|---:|---|---|
| 01 | [Create and Use a Namespace](labs/01-create-and-use-a-namespace/README.md) | Namespaces, labels, annotations |
| 02 | [Label a Worker Node](labs/02-label-a-worker-node/README.md) | Node labels |
| 03 | [Schedule a Pod with nodeSelector](labs/03-schedule-a-pod-with-nodeselector/README.md) | nodeSelector |
| 04 | [Required Node Affinity](labs/04-required-node-affinity/README.md) | Hard scheduling constraints |
| 05 | [Preferred Node Affinity](labs/05-preferred-node-affinity/README.md) | Soft scheduling preferences |
| 06 | [Run Your First Pod](labs/06-run-your-first-pod/README.md) | `kubectl run`, Pod creation |
| 07 | [Pod Labels and Annotations](labs/07-pod-labels-and-annotations/README.md) | Object metadata |
| 08 | [Taints and Tolerations](labs/08-taints-and-tolerations/README.md) | Scheduling exclusions and tolerations |
| 09 | [A Multi-Container Pod](labs/09-multi-container-pod/README.md) | Multi-container workloads |

## Repository Structure

```text
cka-hands-on-labs/
├── README.md
└── labs/
    ├── 01-create-and-use-a-namespace/
    │   └── README.md
    ├── 02-label-a-worker-node/
    │   └── README.md
    ├── 03-schedule-a-pod-with-nodeselector/
    │   └── README.md
    ├── 04-required-node-affinity/
    │   └── README.md
    ├── 05-preferred-node-affinity/
    │   └── README.md
    ├── 06-run-your-first-pod/
    │   └── README.md
    ├── 07-pod-labels-and-annotations/
    │   └── README.md
    ├── 08-taints-and-tolerations/
    │   └── README.md
    └── 09-multi-container-pod/
        └── README.md
```

## Lab Environment

The exported terminal outputs show Kubernetes `v1.37.1` and nodes named `cplane-01`, `node-01`, and `node-02`.

Commands and outputs are retained from the notes where available. Some labs in the export contained screenshots rather than text outputs; those screenshots have not been copied into this repository.

## How to Use

1. Open a lab from the index.
2. Review its objective and prerequisites.
3. Run the commands in your Kubernetes environment.
4. Apply the manifest, where provided.
5. Verify the resulting resource state.
6. Clean up lab resources when finished.

> **Note:** These are hands-on learning notes, not a production deployment guide. Review namespace names, node labels, and cluster-specific assumptions before running commands.

## Learning Progress

- [x] Namespace creation and metadata
- [x] Worker node labeling
- [x] Pod scheduling with `nodeSelector`
- [x] Required node affinity
- [x] Preferred node affinity
- [x] Basic Pod creation
- [x] Pod labels and annotations
- [x] Taints and tolerations
- [x] Multi-container Pods

## References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [kubectl Reference](https://kubernetes.io/docs/reference/kubectl/)

---

**Maintained as part of my hands-on CKA preparation.**
