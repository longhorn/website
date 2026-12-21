---
title: Volume Conditions
weight: 7
---

## Volume Conditions 

Volume conditions describe the current status of a volume and potential issues that may occur.
- `Scheduled`: All replicas were scheduled successfully. 
    If Longhorn was unable to schedule any of the replicas, the condition is set to `false` and error messages are displayed. The condition is set to `true` when the setting [Allow Volume Creation With Degraded Availability](../../../references/settings#allow-volume-creation-with-degraded-availability) is enabled and at least one replica is scheduled.
- `TooManySnapshots`: This specific volume has more than 100 snapshots.
    Longhorn allows you to create a maximum of 250 snapshots for each volume. For more information about configuring the maximum snapshot count, see [Snapshot Space Management](../../../snapshots-and-backups/snapshot-space-management).
- `Restore`: Longhorn is restoring the volume from a backup.
- `WaitForBackingImage`: The replicas have not started because the backing images must first be synced with their disks.
- `OfflineRebuildingInProgress`: The volume is being rebuilt using offline rebuilding.
- `EndpointNetworkReady`: The Share Manager pod of an RWX volume has an address on the volume's endpoint network.
    Longhorn sets this condition on RWX volumes that have their own endpoint network and on RWX volumes that use the [Endpoint Network for RWX Volume](../../../references/settings#endpoint-network-for-rwx-volume) setting. RWX volumes on the cluster network do not have it. While the Share Manager is stopped, the condition is `Unknown`. When the network is not ready, the reason explains why:
    - `ShareManagerNotRunning` (`False`): The Share Manager pod has not started on the network yet. If the condition stays in this state, check the events of the pod. For example, the NetworkAttachmentDefinition might not exist.
    - `NetworkAttachmentFailed` (`False`): The Share Manager pod is running, but it has no address on the network.
    - `EndpointNetworkSettingNotApplied` (`Unknown`): The setting was changed, but Longhorn applies the change only after all RWX volumes that use the setting are detached. Volumes with their own endpoint network never report this reason.

    For more information, see [Storage Network](../../../advanced-resources/deploy/storage-network#setting-endpoint-network-for-a-single-rwx-volume).

## Engine Conditions

Engine conditions describe the current status of an engine and potential issues that may occur.
`FilesystemReadOnly`: The state of the current volume mount point has changed to read-only. 
This change may prevent workloads from writing data to the volume. For troubleshooting information, see [Volume Recovery](../../../high-availability/recover-volume).


## Replica Conditions

Replica conditions describe the current status of a replica and potential issues that may occur.
- `RebuildFailed`: The replica failed to rebuild.
- `WaitForBackingImage`: The replicas have not started because the backing images must first be synced with their disks.