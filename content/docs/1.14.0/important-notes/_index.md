---
title: Important Notes
weight: 1
---

This page summarizes the key notes for Longhorn v{{< current-version >}}.
For the full release note, see the Longhorn v{{< current-version >}} release notes on GitHub.

- [Breaking Changes](#breaking-changes)
  - [Deprecation of legacy v2 linked clone volumes](#deprecation-of-legacy-v2-linked-clone-volumes)
  - [Optional restriction of CSI controller Secret access](#optional-restriction-of-csi-controller-secret-access)
- [V2 Data Engine](#v2-data-engine)
  - [General Availability](#general-availability)
  - [Notice](#notice)
    - [Volume Attach Latency at Scale](#volume-attach-latency-at-scale)
    - [ARM64 NVMe-backed Block-Type Node Disk Limitation](#arm64-nvme-backed-block-type-node-disk-limitation)
    - [UBLK Frontend Kernel Limitation](#ublk-frontend-kernel-limitation)
    - [Longhorn System Upgrade](#longhorn-system-upgrade)
  - [Full Interrupt Mode](#full-interrupt-mode)
  - [V2 Dedicated CPU Requirements](#v2-dedicated-cpu-requirements)
  - [CPU Isolation Enabled by Default](#cpu-isolation-enabled-by-default)
- [Sharding Storage (Experimental)](#sharding-storage-experimental)
- [Important Fixes](#important-fixes)
  - [Linked-Clone Backup Restore](#linked-clone-backup-restore)
  - [CSI Volume Clone with Strict-Local Data Locality](#csi-volume-clone-with-strict-local-data-locality)
  - [Longhorn Node Removal After Kubernetes Node Deletion](#longhorn-node-removal-after-kubernetes-node-deletion)
  - [Backing Image Copies on IPv6 Clusters](#backing-image-copies-on-ipv6-clusters)
- [General](#general)
  - [Kubernetes Version Requirement](#kubernetes-version-requirement)
  - [Manual Checks Before Upgrade](#manual-checks-before-upgrade)
  - [Data Engine-Specific Default Data Path](#data-engine-specific-default-data-path)
- [Scheduling](#scheduling)
  - [Volume Topology Constraint](#volume-topology-constraint)
  - [Scheduler Extender](#scheduler-extender)
- [Resource Efficiency](#resource-efficiency)
  - [Longhorn Global Manager](#longhorn-global-manager)
  - [In-Place CPU Resize for V1 Instance Manager Pods](#in-place-cpu-resize-for-v1-instance-manager-pods)
- [Snapshots and Backups](#snapshots-and-backups)
  - [Volume Group Snapshot Support](#volume-group-snapshot-support)
  - [Application-Consistent Snapshots](#application-consistent-snapshots)
  - [Age-Based Retention for Recurring Jobs](#age-based-retention-for-recurring-jobs)
- [Networking](#networking)
  - [Internal Network Policies](#internal-network-policies)
  - [Per-Volume Endpoint Network for RWX Volumes](#per-volume-endpoint-network-for-rwx-volumes)

## Breaking Changes

### Deprecation of legacy v2 linked clone volumes

V2 linked-clone volumes created in v1.12.0 or earlier are marked as legacy and deprecated starting in v1.12.1. The new linked-clone architecture introduced in [Ticket #12552](https://github.com/longhorn/longhorn/issues/12552) is not compatible with the legacy design.

After upgrading to v1.12.1 or later, **legacy linked-clone volumes cannot be operated on except for detachment and deletion**.

To replace, create new linked-clone volumes from the same source volumes that back the legacy ones. As long as a legacy volume exists, its source volume is guaranteed to still be present, so you can create a replacement linked clone directly; no data copy is required.

For more information, see [Ticket #12552](https://github.com/longhorn/longhorn/issues/12552).

### Optional restriction of CSI controller Secret access

Longhorn v{{< current-version >}} runs the CSI controller sidecars with the dedicated `longhorn-csi-service-account`, separate from the Longhorn manager and node plugin. The base `longhorn-csi-role` and `longhorn-csi-bind` remain Secret-free.

The released Helm chart and static installation manifests grant the CSI service account **cluster-wide `get` access to core Kubernetes Secrets by default**. The grant is implemented by `longhorn-csi-secret-role` and `longhorn-csi-secret-bind`: the ClusterRole contains only `get` on `secrets`, and the ClusterRoleBinding names exactly `longhorn-csi-service-account` in the Longhorn release namespace. This broad grant is intentional for CSI sidecar compatibility; review it against your cluster's Secret access policy.

The default grant is rendered for both fresh and upgraded installations, regardless of StorageClass parameters. It is static and installation-controlled: it is not created or removed by `longhorn-driver-deployer` startup, so changing StorageClasses does not trigger reconciliation and no deployer restart is needed. Deleting it is not automatically reversed by the deployer; only a later apply with the grant enabled can recreate it. Helm users who do not want controller-side Secret access must set `csi.allowControllerSecretAccess=false`; Helm then renders neither `longhorn-csi-secret-role` nor `longhorn-csi-secret-bind`.

Before disabling access, remove historical provisioner-side Secret parameters from StorageClasses using the migration guide below. Otherwise, new provisioning with those classes can fail. Review any custom controller-side Secret requirements separately.

For installations managed by applying a release manifest, opt out by deleting `longhorn-csi-secret-bind` and keeping that binding out of every future apply. The now-unbound `longhorn-csi-secret-role` may also be removed. Verify the local manifest or overlay will not restore either object. If access is disabled, existing workloads continue to use their node-side Secret references; do not edit or replace their PVs, rotate their encryption keys, or delete their encryption Secrets.

The optional [encrypted-volume Secret migration guide](/kb/how-to-migrate-encrypted-volumes-to-node-only-secrets) covers the historical StorageClass-only cleanup for administrators who choose to opt out. StorageClass parameters are immutable, so the procedure recreates each same-name class after removing only historical `csi.storage.k8s.io/provisioner-secret-*` parameters. Preserve all other fields, including node-side Secret parameters, labels, annotations, and default-class designation. The procedure does not touch existing PVCs, PVs, Longhorn volumes, CSI volume handles, or PV deletion annotations; no backup, detach, rebind, or PV replacement is required. A best-effort Secret read during a later deletion may be logged as denied by the external-provisioner, but deletion continues; do not restore broad controller access or remove PV deletion annotations to suppress that message.

This SC-only migration is documented only for historical provisioner-only parameters. Do not assume that custom `controller-publish-secret-*`, `controller-expand-secret-*`, generic Secret parameters, deprecated parameter spellings, or other custom controller configurations become safe or preserve controller-side behavior after the cleanup.

## V2 Data Engine

### General Availability

The V2 Data Engine became generally available in Longhorn v1.12.0. This milestone reflects improvements in stability, networking support, and feature maturity, making V2 volumes suitable for production use in supported environments.

Longhorn v1.13.0 builds on that GA foundation with [live upgrade](#longhorn-system-upgrade) support for V2 volumes and refined V2 linked-clone feature. It also continues to improve V2 volume stability.

For a summary of the current data engine behavior differences and feature support, see [Data Engine Comparison](../data-engine-comparison).

For more information, see [Issue #6229](https://github.com/longhorn/longhorn/issues/6229).

### Notice

#### Volume Attach Latency at Scale

In environments with a growing number of attached V2 volumes, increased attach latency has been observed for subsequent volumes. Initial analysis suggests this may be related to NVMe-TCP connection handling at scale, though the precise layer (SPDK user-space or Linux kernel) has not yet been identified. Further investigation is in progress. For follow-up status, see [Issue #13241](https://github.com/longhorn/longhorn/issues/13241).

#### ARM64 NVMe-backed Block-Type Node Disk Limitation

On ARM64 systems, V2 volumes may experience stuck I/O when SPDK is configured with two or more CPU cores and node disks use the NVMe driver. The root cause may lie in either the Linux kernel or SPDK itself, and further investigation is required. As a workaround, use [AIO-backed node disks](../nodes-and-volumes/nodes/multidisk#using-aio-disks) instead of [NVMe-backed node disks](../nodes-and-volumes/nodes/multidisk#using-nvme-disks) on ARM64 systems. For follow-up status, see [Issue #13243](https://github.com/longhorn/longhorn/issues/13243).

#### UBLK Frontend Kernel Limitation

This feature is experimental. On kernel v6.17, attaching a UBLK volume can cause a kernel panic. Do not use the UBLK frontend on this kernel version.

For more information, see [Issue #13509](https://github.com/longhorn/longhorn/issues/13509) and [UBLK Frontend Support](../advanced-resources/v2-data-engine/ublk-frontend-support).

#### Longhorn System Upgrade

For upgrades to Longhorn v1.13.0, [V2 Data Engine live upgrade](../deploy/upgrade/v2-instance-upgrade/) is supported only from Longhorn v1.12.2. Upgrades from earlier versions, such as Longhorn v1.12.0 and v1.12.1, do not support V2 Data Engine live upgrade.

For more information, see [V2 Data Engine live upgrade](../deploy/upgrade/v2-instance-upgrade/).

### Full Interrupt Mode

Interrupt mode for the V2 Data Engine, available since v1.10.0, no longer polls for I/O completions in Longhorn v{{< current-version >}}. The kernel wakes the V2 Data Engine when I/O completes, so idle instance-manager pods use very little CPU. Latency can be slightly higher than in polling mode under sustained heavy I/O.

Polling mode remains the default. To enable interrupt mode, set `data-engine-interrupt-mode-enabled` to `{"v2":"true"}`. The setting applies to all V2 volumes and can be changed only when no V2 volumes are attached.

For more information, see:
* [Issue #11662](https://github.com/longhorn/longhorn/issues/11662)
* [Interrupt Mode Support](../advanced-resources/v2-data-engine/interrupt-mode)
* [Data Engine Interrupt Mode Enabled](../references/settings/#data-engine-interrupt-mode-enabled)

### V2 Dedicated CPU Requirements

When assigning CPU cores to the V2 Data Engine, ensure that the V2 instance-manager pod has enough guaranteed CPU resources to cover the assigned cores. This provides dedicated CPU availability for SPDK reactors, prevents CPU contention, and helps maintain predictable performance and V2 Data Engine stability.

You can verify that the guaranteed CPU resources match the CPU cores specified by `data-engine-cpu-mask` or `data-engine-number-of-cpu-cores`. For more details, see [Guaranteed Instance Manager CPU](../references/settings/#guaranteed-instance-manager-cpu), [Data Engine CPU Mask](../references/settings/#data-engine-cpu-mask), and [Data Engine Number of CPU Cores](../references/settings/#data-engine-number-of-cpu-cores).

### CPU Isolation Enabled by Default

Longhorn v{{< current-version >}} enables [Data Engine CPU Isolation](../references/settings/#data-engine-cpu-isolation-enabled) by default for the V2 Data Engine (`{"v2":"true"}`). This keeps hardware interrupts and other kernel work off the CPU cores used by the V2 Data Engine, so it is not interrupted while it processes I/O.

CPU isolation applies only in polling mode. When [interrupt mode](#full-interrupt-mode) is enabled, Longhorn skips it automatically regardless of this setting.

For more information, see:
* [Issue #13724](https://github.com/longhorn/longhorn/issues/13724)
* [Issue #13973](https://github.com/longhorn/longhorn/issues/13973)
* [Data Engine CPU Isolation Enabled](../references/settings/#data-engine-cpu-isolation-enabled)

## Sharding Storage (Experimental)

Longhorn v1.12.1 introduces storage sharding for the V2 Data Engine as an experimental feature. Instead of storing a full copy of the volume on each replica, sharding splits the volume into data and parity chunks using erasure coding and distributes them across multiple nodes. This allows a volume to grow beyond the capacity of a single disk or node while using less disk space to achieve the same level of fault tolerance.

Because this feature is experimental, it is intended for evaluation and testing only and is not recommended for production use.

For more information, see [Issue #1061](https://github.com/longhorn/longhorn/issues/1061) and [Sharding Storage](../advanced-resources/sharding-storage).

## Important Fixes

### Linked-Clone Backup Restore

Backups of V2 linked-clone volumes now record the source volume and the snapshot the clone was created from. A restore fails if the source volume or that snapshot no longer exists.

Previously, the restore succeeded and produced a corrupted volume.

For more information, see [Issue #13714](https://github.com/longhorn/longhorn/issues/13714) and [CSI Volume Clone](../snapshots-and-backups/csi-volume-clone).

### CSI Volume Clone with Strict-Local Data Locality

When cloning a volume with `dataLocality: strict-local`, Longhorn now attaches the clone for its data copy on a node that matches the volume's `nodeSelector` and `diskSelector`.

Previously, this node was chosen without checking the selectors, and `strict-local` pinned the clone's single replica to it. If the node did not match the selectors, the replica could not be scheduled. The clone then failed with `hard affinity cannot be satisfied`.

For more information, see [Issue #12792](https://github.com/longhorn/longhorn/issues/12792).

### Longhorn Node Removal After Kubernetes Node Deletion

Longhorn now allows you to clean up a Longhorn node after the Kubernetes node was deleted without evicting it first. You can disable scheduling on the node, remove its remaining replicas and engines, and then delete it.

Previously, the Longhorn admission webhook rejected the request to disable scheduling because the disk status of a deleted node can no longer be synced. Because a schedulable node cannot be deleted, the Longhorn node remained in the cluster until the webhook was disabled.

Evicting a node before deleting it from the cluster is still the recommended procedure.

For more information, see [Issue #13494](https://github.com/longhorn/longhorn/issues/13494) and [Graceful Node Removal](../nodes-and-volumes/nodes/graceful-node-removal).

### Backing Image Copies on IPv6 Clusters

The backing image manager now copies backing images over the cluster's IP family and the storage network, like the other Longhorn components.

Previously, it always used IPv4. On IPv6 single-stack and IPv6-first dual-stack clusters, a backing image could not be copied to other nodes, so it stayed at one copy.

For more information, see [Issue #13864](https://github.com/longhorn/longhorn/issues/13864) and [Backing Image](../advanced-resources/backing-image/backing-image).

## General

### Kubernetes Version Requirement

Because the CSI external provisioner is upgraded to v6.3.0, all clusters must be running Kubernetes v1.34 or later before upgrading to Longhorn v{{< current-version >}}.

### Manual Checks Before Upgrade

Automated pre-upgrade checks do not cover all scenarios. Manual checks via kubectl or the UI are recommended:

- For V2 Data Engine volumes, check the [V2 live upgrade prerequisites](../deploy/upgrade/v2-instance-upgrade/#prerequisites). If your deployment does not meet these prerequisites, detach all V2 volumes and ensure their replicas are stopped before upgrading.
- Avoid upgrading when volumes are in the "Faulted" state, as unusable replicas may be deleted, causing permanent data loss if no backups exist.
- Avoid upgrading if a failed BackingImage exists. See [Backing Image](../advanced-resources/backing-image/backing-image) for details.
- Creating a [Longhorn system backup](../advanced-resources/system-backup-restore/backup-longhorn-system) before upgrading is recommended to ensure recoverability.

### Data Engine-Specific Default Data Path

The [Default Data Path](../references/settings/#default-data-path) setting is now data engine-specific. The new default value is `{"v1":"/var/lib/longhorn/","v2":""}`.

- `v1`: An absolute directory path for the filesystem-type default disk. Block device paths and PCI BDF addresses are rejected. If empty, `/var/lib/longhorn/` is used when default disks are created.
- `v2`: A block device path (`/dev/...`) or a PCI BDF address for the block-type default disk. If empty, no block-type default disk is created.

When Longhorn creates default disks on a new node, it creates a filesystem-type disk from the `v1` value if the V1 Data Engine is enabled. It also creates a block-type disk from the `v2` value if the V2 Data Engine is enabled, the `v2` value is not empty, and the V2 Data Engine is not disabled on the node.

During the upgrade to Longhorn v{{< current-version >}}, an existing single value is converted based on its format. The value is assigned to one data engine only, and the other data engine's value is left empty:

| Existing value | Converted value |
| --- | --- |
| A directory path, for example `/mnt/longhorn/` | `{"v1":"/mnt/longhorn/","v2":""}` |
| A block device path or PCI BDF address, for example `/dev/sdb` | `{"v1":"","v2":"/dev/sdb"}` |

Single values supplied at installation time, for example through the `longhorn-default-setting` ConfigMap, are converted the same way.

> **Important:** If the setting previously contained a block device path or a PCI BDF address, the upgrade stores an empty `v1` value. When Longhorn creates default disks on a new node, an empty `v1` value means `/var/lib/longhorn/`. As a result, new nodes get a filesystem-type default disk at `/var/lib/longhorn/` as well as the block-type disk. To avoid this, set the `v1` value to the directory you want, disable the V1 Data Engine, or use [Create Default Disk on Labeled Nodes](../references/settings/#create-default-disk-on-labeled-nodes). Existing nodes keep their disks.

For more information, see [Issue #13532](https://github.com/longhorn/longhorn/issues/13532) and [Default Disks and Node Configuration](../nodes-and-volumes/nodes/default-disk-and-node-config).

## Scheduling

### Volume Topology Constraint

Longhorn v{{< current-version >}} adds the `volumeTopology` StorageClass parameter to keep a volume's replicas in the zone or region where it was provisioned. Previously, zone labels only spread replicas apart, so a rebuild could place a replica in a different zone from the workload.

- `any` (default): no constraint.
- `zonal`: replicas stay in the zone chosen at provisioning time, including during rebuilds and replica count changes. With `WaitForFirstConsumer`, this is the zone the pod is scheduled to. With `Immediate` binding, the zone is selected from the provisioner-supplied topology at creation time, and the first consumer pod is constrained to that zone through the PV `nodeAffinity`.
- `regional`: same as `zonal`, but for regions.

If the chosen zone or region has no capacity, scheduling waits rather than falling back to another one. Clusters without topology labels are unaffected. A StorageClass with `volumeTopology: zonal` and `replicaZoneSoftAntiAffinity: disabled` is rejected at provisioning time.

For more information, see [Issue #13493](https://github.com/longhorn/longhorn/issues/13493) and [Topology-Aware Provisioning](../nodes-and-volumes/nodes/topology-aware-provisioning).

### Scheduler Extender

Longhorn v{{< current-version >}} adds a scheduler extender that lets kube-scheduler check actual Longhorn disk capacity when placing pods. Without it, kube-scheduler relies on `CSIStorageCapacity` objects, which have three limitations:

- The reported capacity lags behind when many pods are created at once.
- A pod with several PVCs is not checked against the combined space it needs across disks.
- A pod whose PVCs are already bound is rescheduled without any capacity check.

The extender reads Longhorn node and disk state directly. It also pins a restarted pod to the node that already holds all of its replicas, which makes it most useful for volumes with `best-effort` data locality.

The extender runs inside longhorn-manager under leader election, so there is no extra component to deploy. It requires a change to the kube-scheduler configuration, which is not possible on managed Kubernetes offerings such as GKE and EKS.

For more information, see [Issue #12591](https://github.com/longhorn/longhorn/issues/12591).

## Resource Efficiency

### Longhorn Global Manager

Longhorn v{{< current-version >}} moves the cluster-wide pod and PV controllers out of the longhorn-manager DaemonSet into a new `longhorn-global-manager` Deployment. Previously, every longhorn-manager pod watched every pod in the cluster, so kube-apiserver load and longhorn-manager memory grew with the number of nodes and pods. Now one elected leader runs these controllers, and longhorn-manager watches only the `longhorn-system` namespace.

The Deployment is created on install and upgrade, with three replicas by default (`longhornGlobalManager.replicas`): one leader and two standby replicas ready to take over. Before upgrading, make sure at least one of its pods can be scheduled. See [Upgrading Longhorn Manager](../deploy/upgrade/longhorn-manager).

For more information, see:
* [Issue #13059](https://github.com/longhorn/longhorn/issues/13059)
* [Longhorn Global Manager](../terminology/#longhorn-global-manager)
* [Longhorn Global Manager Settings](../references/helm-values/#longhorn-global-manager-settings)
* [Networking](../references/networking/#longhorn-global-manager)

### In-Place CPU Resize for V1 Instance Manager Pods

Longhorn v{{< current-version >}} applies changes to the **Guaranteed Instance Manager CPU** setting and to a node's **Instance Manager CPU Request** to running V1 Data Engine instance manager pods through Kubernetes in-place pod resize. Previously, a new CPU request took effect only after the instance manager pod was restarted, which happened only after all volumes using that pod were detached. On nodes running Kubernetes v1.35 or later, Longhorn now updates the CPU request of the running pod, so volumes stay attached and I/O is not interrupted. The previous restart behavior still applies when the change sets or removes the CPU request (from or to `0`), when the node runs an older Kubernetes version, or when Kubernetes rejects the resize. The V2 Data Engine is not affected by this change.

For more information, see [Guaranteed Instance Manager CPU](../references/settings/#guaranteed-instance-manager-cpu) and [Issue #11029](https://github.com/longhorn/longhorn/issues/11029).

## Snapshots and Backups

### Volume Group Snapshot Support

Longhorn v{{< current-version >}} can snapshot a set of volumes as one group with a single request. You can create snapshot groups from the Longhorn UI, with kubectl, or by creating Kubernetes `VolumeGroupSnapshot` objects through CSI. The CSI path also supports group backups.

The UI and kubectl paths work out of the box. The CSI path is disabled by default: it requires the VolumeGroupSnapshot CRDs, the `CSIVolumeGroupSnapshot` feature gate on the snapshot-controller, and a Longhorn toggle. For the setup steps, see [Enable CSI Volume Group Snapshot Support](../snapshots-and-backups/csi-snapshot-support/enable-csi-volume-group-snapshot-support).

> **Important: Snapshot Consistency**
> Each member volume is snapshotted independently, meaning the group is **not** captured at a single point in time by default. To capture one consistent moment, use [application-consistent snapshots](#application-consistent-snapshots).

For more information, see:
* [Issue #13349](https://github.com/longhorn/longhorn/issues/13349)
* [Create a Snapshot Group](../snapshots-and-backups/snapshot-groups)
* [CSI VolumeGroupSnapshot Associated with Longhorn Snapshot Group](../snapshots-and-backups/csi-snapshot-support/csi-volume-group-snapshot)

### Application-Consistent Snapshots

Longhorn v{{< current-version >}} can pause an application before taking a snapshot group and resume it afterward, so all member snapshots capture one consistent moment.

To use this feature, define the pause and resume commands in a `VolumeHookPolicy` in the application's namespace, then create the snapshot group with `hooks: command`. A new hook executor Deployment in `longhorn-system` executes the commands in the application's pods. This requires a RoleBinding in the application's namespace.

During the upgrade, creating a group with `hooks: command` is rejected until every longhorn-manager pod runs the new version. Snapshots and backups taken per volume or by a recurring job do not run hooks; when a `VolumeHookPolicy` covers the volume, Longhorn emits a `HookPolicyBypassed` warning.

For more information, see:
* [Issue #2128](https://github.com/longhorn/longhorn/issues/2128)
* [Application-Consistent Snapshots](../snapshots-and-backups/application-consistent-snapshots)

### Age-Based Retention for Recurring Jobs

Longhorn v{{< current-version >}} adds an `age-based` retention policy for snapshot, backup, and system backup recurring jobs. Set `retentionPolicy` to `age-based` and `retainAge` to a duration such as `720h`. On each run, the job deletes snapshots or backups older than `retainAge`, regardless of how many exist or how often the job runs. Supported units are `s`, `m`, and `h`, so write `24h` for one day.

The `count-based` policy remains the default, and existing recurring jobs keep it after the upgrade, so their behavior does not change. The two policies do not combine: `count-based` ignores `retainAge`, and `age-based` ignores `retain`.

For more information, see [Issue #12060](https://github.com/longhorn/longhorn/issues/12060).

## Networking

### Internal Network Policies

Longhorn v1.12.1 enables ingress `NetworkPolicy` resources for internal component endpoints and RPCs by default, including the instance-manager gRPC endpoint used for engine control. The policies take effect only when the CNI plugin enforces `NetworkPolicy`. Otherwise, the resources are created but have no effect. For details, see [Network Policy](../advanced-resources/security/network-policy).

Longhorn v1.12.2 resolves the CNI compatibility issues found in v1.12.1 by providing two Helm values to manage the affected traffic paths:

- **`networkPolicies.v1DataEngineInitiatorSourceCIDRs`**: Controls source filtering for the V1 iSCSI target on TCP port 3260. In v1.13.0 and in v1.12.x starting with v1.12.2, an empty list leaves this port without source filtering, allowing any source that can reach instance-manager to connect to TCP/3260. If populated, the CIDRs restrict connections to the effective sources observed by the CNI, so the required values are CNI-specific. The default changed in v1.13.1; see below.
- **`networkPolicies.recoveryBackendAdditionalIngressPorts`**: Adds TCP ingress ports to the recovery backend (defaults to an empty list). Add `15008` when using Istio Ambient, which uses HTTP-Based Overlay Network Environment (HBONE) on this port. This should only be configured for applicable mesh transports.

For migration instructions from v1.12.1 and targeted workarounds, see [Troubleshooting volume attachment stuck due to CNI NetworkPolicies](../../../kb/troubleshooting-volume-attachment-stuck-cni-networkpolicies).

Starting in v1.13.1, the `instance-manager` policy renders the TCP/3260 rule only when `networkPolicies.v1DataEngineInitiatorSourceCIDRs` is non-empty, with one `ipBlock` per CIDR. With the default empty list, no dedicated TCP/3260 rule is generated, so pods other than the Longhorn components already allowed by the policy can no longer connect to the V1 iSCSI target, whether they run on the same node or on other nodes. The V1 `blockdev` frontend continues to work on CNIs that follow the Kubernetes NetworkPolicy rule that traffic from the pod's own node is always allowed, because the kernel iSCSI initiator runs in the host network namespace and logs in to the instance-manager pod on the same node. Host processes and `hostNetwork` pods on the same node can still reach TCP/3260, because Kubernetes treats them as node traffic.

Set the value before or together with the upgrade to v1.13.1 or later (for example, with `helm upgrade --set` or a values file) if any of the following applies. Otherwise, V1 volume attachment can get stuck.

- **Istio Ambient**: Ambient rewrites the source of node-local host-to-pod traffic to fixed link-local addresses. Set `169.254.7.127/32` and, on dual-stack or IPv6 clusters, also `fd16:9254:7127:1337:ffff:ffff:ffff:ffff/128`. See the [Istio Ambient NetworkPolicy documentation](https://istio.io/latest/docs/ambient/usage/networkpolicy/).
- **Other CNIs that rewrite the source of host-originated traffic** so that it is no longer treated as node traffic: Set the source observed in the CNI verdict or flow logs. The required values are CNI-specific.
- **V1 volumes that use the `iscsi` frontend**: Add the CIDRs of the external initiators that connect to `<instance-manager-pod-ip>:3260`. Setting `["0.0.0.0/0", "::/0"]` restores the previous behavior without source filtering, which is not recommended.

Manifest installations (`longhorn.yaml`) have no dedicated TCP/3260 rule. If you need one, apply an additive NetworkPolicy as described in the knowledge base article above. For more information, see [Issue #14416](https://github.com/longhorn/longhorn/issues/14416).

For the Kubernetes distribution and CNI combinations validated with `networkPolicies.restrictInternalTraffic` enabled, see [CNI Plugin Compatibility](../best-practices#cni-plugin-compatibility). If your combination is not listed, test the policies in a non-production environment before upgrading.

> **Note:**
> ServiceMonitor discovery does not automatically authorize network traffic. Cross-namespace Prometheus scrapers might be blocked by the Longhorn Manager's network policy. To allow this traffic, apply a scoped additive policy as detailed in the [Prometheus and Grafana setup](../monitoring/prometheus-and-grafana-setup) guide.

For Helm installations, opt out by explicitly setting `networkPolicies.restrictInternalTraffic=false` in the values file or passing `--set networkPolicies.restrictInternalTraffic=false` when running or retrying `helm upgrade`. Use `--reuse-values` with `helm upgrade` when appropriate to retain previous release settings. Keep this separate from `networkPolicies.enabled`, which controls only the UI frontend policy. See the [Helm upgrade documentation](https://helm.sh/docs/helm/helm_upgrade/) for command behavior.

After a successful upgrade with `networkPolicies.restrictInternalTraffic=false`, the six internal NetworkPolicy templates render nothing (they are excluded from the output), and policies owned by the Helm release are removed. Preview the rendered output with `helm upgrade --dry-run` or `helm template`; do not add `--reuse-values` to `helm template`. If installed, `helm diff` can optionally compare the changes.

For manifest installations, delete only these six internal NetworkPolicy resources:

- `backing-image-data-source`
- `backing-image-manager`
- `instance-manager`
- `longhorn-manager`
- `longhorn-recovery-backend`
- `longhorn-webhook`

These resources are defined in `longhorn.yaml` and `longhorn-okd.yaml`. Do not use `kubectl delete -f` on an entire Longhorn manifest or delete the Longhorn installation. Applying either unmodified manifest later recreates the policies.

If an upgrade fails because these policies block required traffic, set `networkPolicies.restrictInternalTraffic=false` and retry the same upgrade.

For more information, see [Issue #13438](https://github.com/longhorn/longhorn/issues/13438).

### Per-Volume Endpoint Network for RWX Volumes

Longhorn v{{< current-version >}} lets you give a single RWX volume its own endpoint network by setting the `endpointNetwork` StorageClass parameter. Previously, every RWX volume used the network from the [Endpoint Network for RWX Volume](../references/settings/#endpoint-network-for-rwx-volume) setting, so RWX volumes could not be exposed on separate, isolated networks. The setting still applies to RWX volumes that do not set the parameter.

Clients on the volume's network mount the volume directly over NFS. Pods in the Longhorn cluster cannot use such a volume through its PVC, because the Longhorn CSI driver refuses to attach it.

For more information, see [Issue #13695](https://github.com/longhorn/longhorn/issues/13695) and [Storage Network](../advanced-resources/deploy/storage-network#setting-endpoint-network-for-a-single-rwx-volume).
