---
title: Volume Anti-Affinity
weight: 1
---

Volume anti-affinity keeps the volumes of one application on different nodes, in the same way that the application keeps its pods on different nodes.

## Why You Need It

Applications such as Kafka, OpenSearch, and many databases replicate their own data. They usually run as a StatefulSet in which each pod has its own volume with a single replica, and they spread their pods across nodes with pod anti-affinity or topology spread constraints.

Those rules apply to the pods only. Kubernetes does not apply them to the volumes, and Longhorn places each volume independently. The pods can therefore run on three nodes while the data of all three volumes sits on one node:

| | `node-1` | `node-2` | `node-3` |
| --- | --- | --- | --- |
| Pod | `kafka-0` | `kafka-1` | `kafka-2` |
| Volume data | `data-kafka-0`, `data-kafka-1`, `data-kafka-2` | None | None |

If `node-1` fails, all three volumes become unavailable and all three brokers stop, although only one pod was running on that node.

With volume anti-affinity, each volume follows the spreading rules of its pod:

| | `node-1` | `node-2` | `node-3` |
| --- | --- | --- | --- |
| Pod | `kafka-0` | `kafka-1` | `kafka-2` |
| Volume data | `data-kafka-0` | `data-kafka-1` | `data-kafka-2` |

Now a node failure affects one broker only.

You do not write any new rules. You enable one StorageClass parameter, and Longhorn reads the rules that the pods already have.

### How It Differs From Replica Anti-Affinity

The names are similar, but the two features spread different things.

| Feature | What it keeps apart | Typical use |
| --- | --- | --- |
| [Replica anti-affinity](../../nodes-and-volumes/nodes/scheduling) | The replicas of **one volume** | A volume with two or more replicas survives a node failure. |
| Volume anti-affinity | The replicas of **different volumes** that belong to one application | Single-replica volumes of an application do not share a node. |

## Requirements

Volume anti-affinity is for volumes that keep their data on one node. A StorageClass that enables it must meet the following conditions. Longhorn rejects the StorageClass otherwise.

- `numberOfReplicas` is `"1"`.
- `volumeBindingMode` is `WaitForFirstConsumer`. Longhorn must know the pod before it places the volume.
- `dataLayout.type` is not `sharded`.

Linked-clone volumes are not supported either. A linked clone must stay on a node that holds its source volume, so it cannot be kept apart from it.

Upgrade every Longhorn component before you create a StorageClass with this parameter.

## Enable Volume Anti-Affinity

1. Create a StorageClass with `volumeAntiAffinity: "enabled"`.

    ```yaml
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: longhorn-spread
    provisioner: driver.longhorn.io
    volumeBindingMode: WaitForFirstConsumer
    parameters:
      numberOfReplicas: "1"
      dataLocality: "disabled"
      volumeAntiAffinity: "enabled"
    ```

2. Use the StorageClass in the workload. The following StatefulSet already spreads its pods across nodes, and that is the rule Longhorn reads.

    ```yaml
    apiVersion: apps/v1
    kind: StatefulSet
    metadata:
      name: kafka
      namespace: prod
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: kafka
      template:
        metadata:
          labels:
            app: kafka
        spec:
          affinity:
            podAntiAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
              - labelSelector:
                  matchLabels:
                    app: kafka
                topologyKey: kubernetes.io/hostname
          # ...
      volumeClaimTemplates:
      - metadata:
          name: data
        spec:
          storageClassName: longhorn-spread
          # ...
    ```

3. Check the result. Each volume records the rules it took from its pod. An inherited rule is called a term.

    ```bash
    kubectl -n longhorn-system get volumes.longhorn.io <volume-name> -o yaml
    ```

    ```yaml
    spec:
      volumeAntiAffinity: enabled
      inheritedVolumeAntiAffinity:
        pod: prod/kafka-0
        requiredTerms:
        - namespaces:
          - prod
          labelSelector:
            matchLabels:
              app: kafka
    ```

    The volumes of `kafka-1` and `kafka-2` carry the same term. Volumes of different pods that carry the same term are **related**, and Longhorn keeps related volumes on different nodes. To see where the replicas are:

    ```bash
    kubectl -n longhorn-system get replicas.longhorn.io \
      -o custom-columns=VOLUME:.spec.volumeName,NODE:.spec.nodeID
    ```

> **Note:** Longhorn maintains `inheritedVolumeAntiAffinity`. Do not edit it. To change how volumes are spread, change the rules of the pods.

## Which Pod Rules Are Inherited

Longhorn reads three kinds of pod rules.

| Pod rule | Effect on the volume |
| --- | --- |
| Required pod anti-affinity (`requiredDuringSchedulingIgnoredDuringExecution`) | **Required**: the volume is never placed on a node that holds a related volume. If no other node is available, the volume waits. |
| Preferred pod anti-affinity (`preferredDuringSchedulingIgnoredDuringExecution`) | **Preferred**: the volume goes to the node with the fewest related volumes. It never waits. |
| Topology spread constraint (`topologySpreadConstraints`) | **Preferred**, even when `whenUnsatisfiable` is set to `DoNotSchedule`. |

A rule is inherited only when it spreads the pods of the application itself across nodes:

- Its `topologyKey` is `kubernetes.io/hostname`.
- It has a `labelSelector`, and it does not use `namespaceSelector`.
- Its selector matches the labels of the pod that carries the rule.

For example, for a pod with the label `app: kafka`:

| Rule kind | `topologyKey` | Selector | Inherited as |
| --- | --- | --- | --- |
| Required anti-affinity | `kubernetes.io/hostname` | `app: kafka` | Required |
| Preferred anti-affinity | `kubernetes.io/hostname` | `app: kafka` | Preferred |
| Topology spread constraint | `kubernetes.io/hostname` | `app: kafka` | Preferred |
| Required anti-affinity | `kubernetes.io/hostname` | `app: redis` | Not inherited. The rule keeps the pod away from another application. |
| Required anti-affinity | `topology.kubernetes.io/zone` | `app: kafka` | Not inherited. Use `volumeTopology` instead. See [Spread Across Zones and Nodes](#spread-across-zones-and-nodes). |

When a rule is not inherited, Longhorn records a `VolumeAntiAffinityNotInherited` event on the volume, and the message gives the reason:

```text
Spreading rules of pod prod/kafka-0 not inherited: spec.affinity.podAntiAffinity.requiredDuringSchedulingIgnoredDuringExecution[0]: the rule does not select the pod itself
```

To list the events of a volume:

```bash
kubectl -n longhorn-system describe volumes.longhorn.io <volume-name>
```

## How Longhorn Places the Volumes

### Volumes of One Pod

The volumes of one pod are not related to each other. The pod fails when any of its volumes fails, so separating them does not help.

### When the Rules Apply

Longhorn applies the rules whenever it chooses a node for a replica: when the volume is first created, and when the replica is moved by an eviction (for example, during a node drain).

### Data Locality Comes First

- With `dataLocality: "strict-local"`, the replica always stays on the node of the pod, so volume anti-affinity has no effect. The pod rules already spread such volumes.
- With `dataLocality: "best-effort"`, the replica goes to the node of the pod whenever that node can hold it. The rules apply only when the replica has to go to another node.

## Spread Across Zones and Nodes

Longhorn inherits node-level rules only. To make volumes follow pods across zones, combine volume anti-affinity with [`volumeTopology`](../../nodes-and-volumes/nodes/topology-aware-provisioning):

```yaml
parameters:
  numberOfReplicas: "1"
  volumeTopology: "zonal"
  volumeAntiAffinity: "enabled"
```

`volumeTopology: "zonal"` keeps each volume in the zone of its pod, and volume anti-affinity spreads the volumes in each zone across nodes. For example, six Kafka brokers spread across three zones and across nodes within each zone get the same isolation for their data: a zone failure affects two brokers, and a node failure affects one.

## When a Volume Cannot Be Placed

With a required term, a volume waits when every node that could hold it already holds a related volume. Its pod stays in `ContainerCreating` until a node becomes available.

| What you see | Meaning | What to do |
| --- | --- | --- |
| The `Scheduled` condition of the volume is `False`, and its message contains `volume anti-affinity cannot be satisfied` | No node is left for this volume. | Add a node or free one. To place the volume on a shared node anyway, disable volume anti-affinity on the volume. |
| A `ReplicaEvictionBlocked` event on a detached volume | An eviction, for example a node drain, cannot move the replica because no node is left. The message lists the nodes that hold related volumes. | Same as above. |
| The `Scheduled` condition has the reason `WaitingForVolumeAntiAffinityFromPod` | Longhorn is waiting to learn the rules of the pod before the first placement. | Normally, this resolves within moments. If it persists, check that the pod exists and that `longhorn-global-manager` is running. |
| A `VolumeAntiAffinityMultiplePods` event | Multiple pods use the same PVC, so Longhorn cannot determine which pod's rules to follow and leaves the volume's terms unchanged. | Use one PVC per pod for volumes that should be spread. |

To check the condition:

```bash
kubectl -n longhorn-system get volumes.longhorn.io <volume-name> \
  -o jsonpath='{.status.conditions[?(@.type=="Scheduled")]}'
```

### Disable Volume Anti-Affinity on One Volume

```bash
kubectl -n longhorn-system patch volumes.longhorn.io <volume-name> \
  --type merge -p '{"spec":{"volumeAntiAffinity":"disabled"}}'
```

The volume then ignores its terms, and other volumes stop treating it as related. Set the value back to `enabled` to apply the rules again from the next placement.

## Existing Volumes

StorageClass parameters cannot be changed, and existing volumes keep their behavior. To use the feature for an existing workload:

- For new volumes, create a new StorageClass and use it in the workload.
- For an existing single-replica volume, set `spec.volumeAntiAffinity` to `enabled` on the volume. Longhorn then inherits the terms from the pod and applies them starting with the next replica placement.

## Limitations

- **Volumes placed at the same moment.** Longhorn places each volume independently. Related volumes that are placed at the same time can land on one node even with a required term. This can happen when a StatefulSet uses `podManagementPolicy: Parallel`, or when a node drain moves several related volumes at once. With the default `OrderedReady` policy, this is rare.
- **Number of nodes.** A required term needs at least as many nodes as related volumes. With one volume per pod, that is one node per pod. However, because Longhorn places each volume independently rather than grouping a pod's volumes onto one node, a pod with multiple volumes can occupy multiple nodes. Each of those nodes is then blocked from holding related volumes of other pods, so the application can require more nodes than it has pods.
- **Existing replicas.** Longhorn does not move replicas that already share a node. The rules apply from the next placement of a replica.
- **Volumes without a PVC.** Longhorn finds the pod through the PVC. A volume that is not used through a PVC inherits nothing.

## Related Documentation

- [Storage Class Parameters](../../references/storage-class-parameters)
- [Topology-Aware Provisioning](../../nodes-and-volumes/nodes/topology-aware-provisioning)
- [Data Locality](../data-locality)
- [Scheduling](../../nodes-and-volumes/nodes/scheduling)
- [Issue #6771](https://github.com/longhorn/longhorn/issues/6771)
