---
title: Important Notes
weight: 1
---

This page summarizes the key notes for Longhorn v{{< current-version >}}.
For the full release note, see the Longhorn v{{< current-version >}} release notes on GitHub.

- [General](#general)
  - [Kubernetes Version Requirement](#kubernetes-version-requirement)
  - [Manual Checks Before Upgrade](#manual-checks-before-upgrade)
  - [Node Drain With Strict-Local Volumes](#node-drain-with-strict-local-volumes)
  - [Volume Anti-Affinity](#volume-anti-affinity)
  - [Signed Container Images](#signed-container-images)
  - [Renamed Helm Value for Replica Rebuild Concurrent Sync Limit](#renamed-helm-value-for-replica-rebuild-concurrent-sync-limit)
- [V2 Data Engine](#v2-data-engine)
  - [Notice](#notice)
    - [Periodic Backups Recommended for V2 Volumes](#periodic-backups-recommended-for-v2-volumes)
    - [UBLK Frontend Kernel Limitation](#ublk-frontend-kernel-limitation)
  - [Interrupt Mode Enabled by Default](#interrupt-mode-enabled-by-default)
  - [V2 Dedicated CPU Requirements](#v2-dedicated-cpu-requirements)
- [Local Data Engine (Experimental)](#local-data-engine-experimental)
- [Resource Efficiency](#resource-efficiency)
  - [In-Place CPU Resize for V1 Instance Manager Pods](#in-place-cpu-resize-for-v1-instance-manager-pods)
- [Performance](#performance)
  - [Multiple NFS Connections for RWX Volumes](#multiple-nfs-connections-for-rwx-volumes)
- [Snapshots and Backups](#snapshots-and-backups)
  - [Application-Consistent Snapshots](#application-consistent-snapshots)
  - [Client-Side Backup Encryption](#client-side-backup-encryption)
  - [Recurring Snapshot Groups](#recurring-snapshot-groups)
- [Networking](#networking)
  - [Internal Network Policies](#internal-network-policies)
  - [Per-Volume Endpoint Network for RWX Volumes](#per-volume-endpoint-network-for-rwx-volumes)
  - [Data Plane IP Family in Dual-Stack Clusters](#data-plane-ip-family-in-dual-stack-clusters)
- [Important Fixes](#important-fixes)
  - [V1 and V2 Data Engines](#v1-and-v2-data-engines)
    - [Existing Volume Reformatted During I/O Errors](#existing-volume-reformatted-during-io-errors)
    - [Replica Rebuild Stalled Without a Storage Network Attachment](#replica-rebuild-stalled-without-a-storage-network-attachment)
  - [V1 Data Engine](#v1-data-engine)
    - [Incorrect V1 Backup Data After a Snapshot Purge](#incorrect-v1-backup-data-after-a-snapshot-purge)
    - [Data Loss During V1 Replica Rebuild With Unaligned Concurrent Writes](#data-loss-during-v1-replica-rebuild-with-unaligned-concurrent-writes)
  - [V2 Data Engine](#v2-data-engine-1)
    - [Data Loss When Deleting a V2 Replica With a Matching Name Prefix](#data-loss-when-deleting-a-v2-replica-with-a-matching-name-prefix)
    - [User Snapshots Deleted During V2 Live Upgrade](#user-snapshots-deleted-during-v2-live-upgrade)
    - [New V2 Volume Stuck in the Faulted State](#new-v2-volume-stuck-in-the-faulted-state)

## General

### Kubernetes Version Requirement

Because the CSI external provisioner is upgraded to v6.3.0, all clusters must be running Kubernetes v1.34 or later before upgrading to Longhorn v{{< current-version >}}.

### Manual Checks Before Upgrade

Automated pre-upgrade checks do not cover all scenarios. Manual checks via kubectl or the UI are recommended:

- For V2 Data Engine volumes, check the [V2 live upgrade prerequisites](../deploy/upgrade/v2-instance-upgrade/#prerequisites). If your deployment does not meet these prerequisites, detach all V2 volumes and ensure their replicas are stopped before upgrading.
- Avoid upgrading when volumes are in the "Faulted" state, as unusable replicas may be deleted, causing permanent data loss if no backups exist.
- Avoid upgrading if a failed BackingImage exists. See [Backing Image](../advanced-resources/backing-image/backing-image) for details.
- Creating a [Longhorn system backup](../advanced-resources/system-backup-restore/backup-longhorn-system) before upgrading is recommended to ensure recoverability.

### Node Drain With Strict-Local Volumes

Longhorn v{{< current-version >}} adds the `skip-strict-local-volume-eviction-on-node-drain` setting, which allows a node to be drained when it hosts strict-local volumes. Previously, the drain was blocked for as long as such a volume existed, because its only replica is pinned to the node and cannot be evicted.

The setting is disabled by default, so the existing behavior does not change after an upgrade. It takes effect only when the [Node Drain Policy](../references/settings/#node-drain-policy) is `block-if-contains-last-replica` (default), `block-for-eviction`, or `block-for-eviction-if-contains-last-replica`. When it is enabled, Longhorn allows the drain after all volumes on the node are detached and the replicas of the strict-local volumes are stopped.

> **Warning:** The drained node still holds the only copy of the data of these volumes. Removing the node after the drain results in data loss.

For more information, see:
* [Issue #8753](https://github.com/longhorn/longhorn/issues/8753)
* [Skip Strict-Local Volume Eviction on Node Drain](../references/settings/#skip-strict-local-volume-eviction-on-node-drain)

### Volume Anti-Affinity

Longhorn v{{< current-version >}} adds volume anti-affinity, which places the single-replica volumes of an application on different nodes by following the pod anti-affinity and topology spread rules of its pods. Previously, Longhorn placed each volume independently, so one node failure could affect several volumes of an application even when its pods were running on different nodes.

To use this feature, create a StorageClass with `volumeAntiAffinity: "enabled"`, `numberOfReplicas: "1"`, and `volumeBindingMode: WaitForFirstConsumer`. Upgrade all Longhorn components before creating the StorageClass. Sharded and linked-clone volumes are not supported.

Longhorn follows only the rules that use the `kubernetes.io/hostname` topology key and select the pod itself. If a required pod anti-affinity rule leaves no suitable node, the volume stays unscheduled until a node becomes available.

For more information, see:
* [Issue #6771](https://github.com/longhorn/longhorn/issues/6771)
* [Longhorn Enhancement Proposal](https://github.com/longhorn/longhorn/blob/master/enhancements/20260827-volume-anti-affinity-from-pod.md)

### Signed Container Images

Starting in v{{< current-version >}}, Longhorn component images are signed with [Cosign](https://docs.sigstore.dev/cosign/) keyless signing, so you can verify their origin and integrity. Previously, the images were published without signatures. Verification is optional, and existing deployments are not affected.

For example, to verify the `longhorn-manager` image with Cosign v3.1.0 or later:

```bash
cosign verify docker.io/longhornio/longhorn-manager:v{{< current-version >}} \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-identity "https://github.com/longhorn/longhorn-manager/.github/workflows/build.yml@refs/tags/v{{< current-version >}}"
```

For more information, see:
* [Issue #14542](https://github.com/longhorn/longhorn/issues/14542)
* [Container Image Signing](https://github.com/longhorn/longhorn-manager#container-image-signing)

### Renamed Helm Value for Replica Rebuild Concurrent Sync Limit

Starting in v{{< current-version >}}, the Helm value for the [Replica Rebuild Concurrent Sync Limit](../references/settings/#replica-rebuild-concurrent-sync-limit) setting is `defaultSettings.replicaRebuildConcurrentSyncLimit`. Previously, its name was `defaultSettings.rebuildConcurrentSyncLimit`, and the chart rendered it with a setting name that Longhorn does not know, so the setting did not change.

Helm does not report an error for the old name. If your Helm values use it, change it to `defaultSettings.replicaRebuildConcurrentSyncLimit` before or together with the upgrade.

> **Note:** When you set the new Helm value, Longhorn applies it to the setting during the upgrade and replaces the value that you set in the UI or with `kubectl`. To keep the current value of the setting, set `defaultSettings.replicaRebuildConcurrentSyncLimit` to that value. As an alternative, do not set `defaultSettings.replicaRebuildConcurrentSyncLimit`.

For more information, see [Issue #14943](https://github.com/longhorn/longhorn/issues/14943).

## V2 Data Engine

### Notice

#### Periodic Backups Recommended for V2 Volumes

In the V2 Data Engine, if a snapshot deletion or system-snapshot purge fails or is interrupted partway through (for example, by a disk I/O error, exhausted metadata pages, an `spdk_tgt` crash, an instance-manager pod restart, or a node reboot), inconsistent blobstore metadata can cause V2 volume data corruption, `spdk_tgt` crashes, or a disk lvstore load failure.

To protect against potential data loss, configure periodic backups for V2 volumes and avoid restarting V2 instance-manager pods or rebooting nodes while snapshots are being deleted or purged.

For more information, see [Issue #14474](https://github.com/longhorn/longhorn/issues/14474).

#### UBLK Frontend Kernel Limitation

This feature is experimental. On kernel v6.17, attaching a UBLK volume can cause a kernel panic. Do not use the UBLK frontend on this kernel version.

For more information, see [Issue #13509](https://github.com/longhorn/longhorn/issues/13509) and [UBLK Frontend Support](../advanced-resources/v2-data-engine/ublk-frontend-support).

### Interrupt Mode Enabled by Default

New installations of Longhorn v{{< current-version >}} run the V2 Data Engine in interrupt mode by default (`{"v2":"true"}`). Previously, the default was polling mode, which keeps the assigned CPU cores close to 100% busy even without I/O. In interrupt mode, idle V2 instance-manager pods use very little CPU, but latency can be slightly higher under sustained heavy I/O.

Upgrading does not change the mode of an existing cluster. Longhorn keeps the stored value of `data-engine-interrupt-mode-enabled`, so a cluster that uses polling mode stays in polling mode. To switch modes, detach all V2 volumes, and then set the value to `{"v2":"true"}` for interrupt mode or `{"v2":"false"}` for polling mode.

[Data Engine CPU Isolation](../references/settings/#data-engine-cpu-isolation-enabled) applies only in polling mode. Longhorn skips it in interrupt mode, regardless of its setting.

For more information, see:
* [Issue #14485](https://github.com/longhorn/longhorn/issues/14485)
* [Interrupt Mode Support](../advanced-resources/v2-data-engine/interrupt-mode)
* [Data Engine Interrupt Mode Enabled](../references/settings/#data-engine-interrupt-mode-enabled)

### V2 Dedicated CPU Requirements

When assigning CPU cores to the V2 Data Engine, ensure that the V2 instance-manager pod has enough guaranteed CPU resources to cover the assigned cores. This provides dedicated CPU availability for SPDK reactors, prevents CPU contention, and helps maintain predictable performance and V2 Data Engine stability.

You can verify that the guaranteed CPU resources match the CPU cores specified by `data-engine-cpu-mask` or `data-engine-number-of-cpu-cores`. For more details, see [Guaranteed Instance Manager CPU](../references/settings/#guaranteed-instance-manager-cpu), [Data Engine CPU Mask](../references/settings/#data-engine-cpu-mask), and [Data Engine Number of CPU Cores](../references/settings/#data-engine-number-of-cpu-cores).

## Local Data Engine (Experimental)

Longhorn v{{< current-version >}} adds the Local Data Engine, an LVM-based data engine for applications that replicate their own data and need performance close to that of a local disk. Each volume is an LVM logical volume that the workload accesses directly through the kernel. Previously, strict-local volumes always used the V1 or V2 Data Engine, which routes I/O through the distributed data path even though the only replica is on the same node.

The Local Data Engine is disabled by default. To use it:

1. Enable the `local-data-engine` setting. Longhorn blocks changes to this setting while Local Data Engine volumes are attached.
2. Add a disk of type `lvm` to a Longhorn node. The disk path is one or more empty block devices separated by `;` and cannot be changed later. Disks use `thick` provisioning by default. `thin` provisioning requires the `dm_thin_pool` kernel module on the node.
3. Create a StorageClass with `dataEngine: "local"`, `numberOfReplicas: "1"`, and `dataLocality: "strict-local"`. To use `thin` disks, also set `provisioningMode: "thin"`.

Local Data Engine volumes do not support snapshots, backup and restore, cloning, encryption, filesystem trim, backing images, `ReadWriteMany` access, or live migration in this release.

> **Warning:** Each volume has only one copy of its data, and Longhorn cannot back it up. Losing the node or disk results in data loss. Use the Local Data Engine only for applications that replicate or back up their own data.

For more information, see:
* [Issue #13481](https://github.com/longhorn/longhorn/issues/13481)
* [Longhorn Enhancement Proposal](https://github.com/longhorn/longhorn/blob/master/enhancements/20260826-local-data-engine.md)

## Resource Efficiency

### In-Place CPU Resize for V1 Instance Manager Pods

Longhorn v{{< current-version >}} applies changes to the **Guaranteed Instance Manager CPU** setting and to a node's **Instance Manager CPU Request** to running V1 Data Engine instance manager pods through Kubernetes in-place pod resize. Previously, a new CPU request took effect only after the instance manager pod was restarted, which happened only after all volumes using that pod were detached. On nodes running Kubernetes v1.35 or later, Longhorn now updates the CPU request of the running pod, so volumes stay attached and I/O is not interrupted. The previous restart behavior still applies when the change sets or removes the CPU request (from or to `0`), when the node runs an older Kubernetes version, or when Kubernetes rejects the resize. The V2 Data Engine is not affected by this change.

For more information, see [Guaranteed Instance Manager CPU](../references/settings/#guaranteed-instance-manager-cpu) and [Issue #11029](https://github.com/longhorn/longhorn/issues/11029).

## Performance

### Multiple NFS Connections for RWX Volumes

Longhorn now mounts RWX volumes with four NFS connections (`nconnect=4`) by default to improve throughput. Previously, each mount used a single connection.

The new `rwx-volume-number-of-connections` setting controls the number of connections. To restore the previous behavior, set it to `0`. The setting applies only to new mounts, so RWX volumes that are already mounted keep their current number of connections until they are remounted. It does not apply to volumes whose StorageClass sets the `nfsOptions` parameter. On kernels that do not support `nconnect` (earlier than v5.3), Longhorn mounts the volume without it.

For more information, see:
* [Issue #13330](https://github.com/longhorn/longhorn/issues/13330)
* [ReadWriteMany (RWX) Volume](../nodes-and-volumes/volumes/rwx-volumes)

## Snapshots and Backups

### Application-Consistent Snapshots

Longhorn v{{< current-version >}} can pause an application before taking a snapshot group and resume it afterward, so all member snapshots capture one consistent moment.

To use this feature, define the pause and resume commands in a `VolumeHookPolicy` in the application's namespace, then create the snapshot group with `hooks: command`. A new hook executor Deployment in `longhorn-system` executes the commands in the application's pods. This requires a RoleBinding in the application's namespace.

During the upgrade, creating a group with `hooks: command` is rejected until every longhorn-manager pod runs the new version. Snapshots and backups taken per volume or by a recurring job do not run hooks; when a `VolumeHookPolicy` covers the volume, Longhorn emits a `HookPolicyBypassed` warning.

For more information, see:
* [Issue #2128](https://github.com/longhorn/longhorn/issues/2128)
* [Application-Consistent Snapshots](../snapshots-and-backups/application-consistent-snapshots)

### Client-Side Backup Encryption

Longhorn v{{< current-version >}} adds client-side backup encryption, which encrypts the backup data of a volume before it is written to the backup target. Previously, backups were encrypted only when the volume itself was encrypted.

The feature is disabled by default. To enable it, create a Secret in `longhorn-system` that contains a base64-encoded 32-byte key under `LONGHORN_BACKUP_ENCRYPTION_KEY`, then set the `backup-encryption-secret` setting to the name of the Secret. To use a different key for specific volumes, set the `backupEncryptionSecret` StorageClass parameter.

- The first backup of a volume determines whether its backups are encrypted. Volumes that already have unencrypted backups continue to create unencrypted backups after the feature is enabled.
- Backup metadata, system backups, and backing image backups are not encrypted.
- After upgrading Longhorn, [upgrade the engine](../deploy/upgrade/upgrade-engine) of existing V1 volumes before creating encrypted backups. For V2 volumes, [upgrade the V2 instance manager](../deploy/upgrade/v2-instance-upgrade).
- Longhorn versions earlier than v{{< current-version >}} cannot restore encrypted backups.

> **Warning:** Keep a copy of the key outside the cluster. If the key is lost or changed, backups encrypted with it cannot be restored.

For more information, see [Issue #5220](https://github.com/longhorn/longhorn/issues/5220).

### Recurring Snapshot Groups

Longhorn v{{< current-version >}} adds the `snapshot-group` recurring job task, which creates a snapshot group of the selected volumes on a schedule. Previously, snapshot groups could be created only on demand.

The retention policy of the job applies to the snapshot groups that the job created, not to individual snapshots. A run is skipped if any selected volume cannot join the group, for example, because the volume is faulted, is being restored from a backup, or uses the Local Data Engine.

The `snapshot-delete` task no longer deletes snapshots that belong to a snapshot group. To remove them, delete the snapshot group.

For more information, see:
* [Issue #13821](https://github.com/longhorn/longhorn/issues/13821)
* [Create a Snapshot Group](../snapshots-and-backups/snapshot-groups)
* [Recurring Snapshots and Backups](../snapshots-and-backups/scheduling-backups-and-snapshots)

## Networking

### Internal Network Policies

Longhorn v1.12.1 enables ingress `NetworkPolicy` resources for internal component endpoints and RPCs by default, including the instance-manager gRPC endpoint used for engine control. The policies take effect only when the CNI plugin enforces `NetworkPolicy`. Otherwise, the resources are created but have no effect. For details, see [Network Policy](../advanced-resources/security/network-policy).

Starting in v1.13.1, the `instance-manager` policy renders the TCP/3260 rule only when `networkPolicies.v1DataEngineInitiatorSourceCIDRs` is non-empty, with one `ipBlock` per CIDR. With the default empty list, no dedicated TCP/3260 rule is generated, so pods other than the Longhorn components already allowed by the policy can no longer connect to the V1 iSCSI target, whether they run on the same node or on other nodes. The V1 `blockdev` frontend continues to work on CNIs that follow the Kubernetes NetworkPolicy rule that traffic from the pod's own node is always allowed, because the kernel iSCSI initiator runs in the host network namespace and logs in to the instance-manager pod on the same node. Host processes and `hostNetwork` pods on the same node can still reach TCP/3260, because Kubernetes treats them as node traffic.

Set the value before or together with the upgrade to v1.13.1 or later (for example, with `helm upgrade --set` or a values file) if any of the following applies. Otherwise, V1 volume attachment can get stuck.

- **Istio Ambient**: Ambient rewrites the source of node-local host-to-pod traffic to fixed link-local addresses. Set `169.254.7.127/32` and, on dual-stack or IPv6 clusters, also `fd16:9254:7127:1337:ffff:ffff:ffff:ffff/128`. See the [Istio Ambient NetworkPolicy documentation](https://istio.io/latest/docs/ambient/usage/networkpolicy/).
- **Other CNIs that rewrite the source of host-originated traffic** so that it is no longer treated as node traffic: Set the source observed in the CNI verdict or flow logs. The required values are CNI-specific.
- **V1 volumes that use the `iscsi` frontend**: Add the CIDRs of the external initiators that connect to `<instance-manager-pod-ip>:3260`. Setting `["0.0.0.0/0", "::/0"]` restores the previous behavior without source filtering, which is not recommended.

Manifest installations (`longhorn.yaml`) have no dedicated TCP/3260 rule. If you need one, apply an additive NetworkPolicy as described in [Troubleshooting volume attachment stuck due to CNI NetworkPolicies](../../../kb/troubleshooting-volume-attachment-stuck-cni-networkpolicies). For more information, see [Issue #14416](https://github.com/longhorn/longhorn/issues/14416).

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

### Data Plane IP Family in Dual-Stack Clusters

Longhorn v{{< current-version >}} adds the `data-plane-ip-family` setting, which selects whether the V1 and V2 Data Engines and backing image transfers use IPv4 or IPv6 in a dual-stack cluster. Previously, the IP family depended on the order of the pod or storage network addresses and could differ between nodes.

The setting is empty by default, so the existing address selection does not change after an upgrade. When it is set to `ipv4` or `ipv6`, Longhorn uses only addresses of that family and does not fall back to the other one. The pod network and the storage network, if configured, must both provide the selected family.

Before changing the setting, detach all volumes and [upgrade the engine](../deploy/upgrade/upgrade-engine) of existing V1 volumes. Longhorn then recreates the instance manager and backing image manager pods to apply the change. The setting does not apply to the Local Data Engine.

For more information, see [Issue #13050](https://github.com/longhorn/longhorn/issues/13050).

## Important Fixes

### V1 and V2 Data Engines

#### Existing Volume Reformatted During I/O Errors

Longhorn no longer formats a volume that cannot be read when it is mounted. Previously, temporary I/O errors could prevent Longhorn from detecting the existing filesystem on a volume. Longhorn then treated the volume as empty and ran `mkfs` on it, which could destroy its data.

The mount now fails and is retried until the volume can be read. This also applies to encrypted volumes.

For more information, see [Issue #14042](https://github.com/longhorn/longhorn/issues/14042).

#### Replica Rebuild Stalled Without a Storage Network Attachment

When a storage network is configured, Longhorn now uses an instance-manager pod only after the pod has an IP address on that network. Previously, a pod that was created while Multus was not ready on the node started without the storage network and used its pod IP address instead. Replica rebuilds could then stay at 0%.

Longhorn now replaces such a pod automatically. If the pod is already serving volumes, Longhorn keeps it and replaces it after it becomes idle. To find affected pods, check the `StorageNetworkAttached` condition of the instance manager.

For more information, see:
* [Issue #14127](https://github.com/longhorn/longhorn/issues/14127)
* [Storage Network](../advanced-resources/deploy/storage-network)

### V1 Data Engine

#### Incorrect V1 Backup Data After a Snapshot Purge

A V1 backup now fails when its snapshot is deleted and purged, or trimmed, while the backup is running. Previously, the backup ended in the `Completed` state without an error, but it could contain data that was not in the snapshot.

If a backup fails for this reason, create a new backup from an existing snapshot.

The fix is in the engine image. After upgrading Longhorn, [upgrade the engine](../deploy/upgrade/upgrade-engine) of existing V1 volumes.

For more information, see [Issue #14724](https://github.com/longhorn/longhorn/issues/14724).

#### Data Loss During V1 Replica Rebuild With Unaligned Concurrent Writes

A V1 volume no longer loses data when a write whose offset or length is not a multiple of 4 KiB arrives while a replica is rebuilding. Previously, such a write could overwrite a concurrent write to the same 4 KiB block with stale data.

The fix is in the engine image. After upgrading Longhorn, [upgrade the engine](../deploy/upgrade/upgrade-engine) of existing V1 volumes.

For more information, see [Issue #14447](https://github.com/longhorn/longhorn/issues/14447).

### V2 Data Engine

#### Data Loss When Deleting a V2 Replica With a Matching Name Prefix

Longhorn now rejects a new V2 volume whose name contains a replica name, which has the format `<volume name>-r-<8 hexadecimal digits>`. For example, `vol-r-1a2b3c4d-copy` is rejected. Previously, deleting the replica `vol-r-1a2b3c4d` also deleted the replica data of the volume `vol-r-1a2b3c4d-copy` on the same node.

Dynamically provisioned volumes are not affected, because they are named `pvc-<UUID>`. Existing V2 volumes with such a name can still be used, but they are not protected by this change. To protect the data, back up the volume and restore it to a volume with a different name.

For more information, see [Issue #14782](https://github.com/longhorn/longhorn/issues/14782).

#### User Snapshots Deleted During V2 Live Upgrade

A V2 Data Engine live upgrade now keeps the user-created snapshots of V2 volumes. Previously, a live upgrade to v1.13.0 deleted them.

For more information, see [Issue #14582](https://github.com/longhorn/longhorn/issues/14582).

#### New V2 Volume Stuck in the Faulted State

A new V2 volume no longer becomes `Faulted` when its replica takes longer than usual to create, for example, while another replica is being deleted from the same disk. Previously, Longhorn could mark the replica as failed before its creation finished. A volume with a single replica then stayed `Faulted` and could not be attached.

For more information, see [Issue #14899](https://github.com/longhorn/longhorn/issues/14899).
