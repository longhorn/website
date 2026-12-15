---
title: Storage Network
weight: 8
---

By Default, Longhorn uses the default Kubernetes cluster CNI network that is limited to a single interface and shared with other workloads cluster-wide. In case you have a situation where network segregation is needed, Longhorn supports isolating Longhorn in-cluster data traffic with the Storage Network setting.

The Storage Network setting takes Multus NetworkAttachmentDefinition in `<NAMESPACE>/<NAME>` format.

You can refer to [Comprehensive Document](https://github.com/k8snetworkplumbingwg/multus-cni#comprehensive-documentation) for how to install and set up Multus NetworkAttachmentDefinition.

Applying the setting will add `k8s.v1.cni.cncf.io/networks` annotation and recreate all existing instance-manager, and backing-image-manager pods.
Longhorn will apply the same annotation to any new instance-manager, backing-image-manager, and backing-image-data-source pods.

> **Important**: To ensure that your preferred settings are immediately applied, stop all workloads and detach all Longhorn volumes before configuring the settings.
>
> When all volumes are detached, Longhorn attempts to restart all Instance Manager and Backing Image Manager pods to apply the setting.
> When one or more Longhorn volumes are still attached, the customized setting is applied to the Instance Manager only when no engines and replica instances are running. You are required to reconfigure the setting after detaching the remaining volumes. Alternatively, you can wait for the next setting synchronization, which will occur in an hour.

# Setting Storage Network

## Prerequisite

The Multus NetworkAttachmentDefinition network for the storage network setting must be reachable in pods across different cluster nodes.

You can verify by creating a simple DaemonSet and try ping between pods.

### Setting Storage Network During Longhorn Installation
Follow the [Customize default settings](../customizing-default-settings/) to set Storage Network by changing the value for the `storage-network` default setting

> **Warning:** Longhorn instance-manager will not start if the Storage Network setting is invalid.
>
> You can check the events of the instance-manager Pod to see if it is related to an invalid NetworkAttachmentDefinition with `kubectl -n longhorn-system describe pods -l longhorn.io/component=instance-manager`.
>
> If this is the case, provide a valid `NetworkAttachmentDefinition` and re-run Longhorn install.

### Setting Storage Network After Longhorn Installation

Set the setting [Storage Network](../../../references/settings#storage-network).

> **Warning:** Do not modify the NetworkAttachmentDefinition custom resource after applying it to the setting.
>
> Longhorn is not aware of the updates. Hence this will cause malfunctioning and error. Instead, you can create a new NetworkAttachmentDefinition custom resource and update it to the setting.

### Setting Endpoint Network For RWX Volumes

Configure the setting [Endpoint Network For RWX Volume](../../../references/settings#endpoint-network-for-rwx-volume).

### Setting Endpoint Network For a Single RWX Volume

By default, every RWX volume uses the network from the [Endpoint Network For RWX Volume](../../../references/settings#endpoint-network-for-rwx-volume) setting. You can also give a single RWX volume its own endpoint network. The Share Manager pod of that volume then serves NFS on the volume's network, and clients on that network mount the volume directly.

This is useful when RWX volumes must be reachable from networks that are isolated from each other. Other RWX volumes are not affected and keep using the network from the setting.

A pod in the Longhorn cluster cannot use such a volume through its PVC, because the Longhorn CSI driver refuses to attach it. The volume is intended for external NFS clients, which are typically managed by a platform that integrates with Longhorn. For details, see [Limitations](#limitations-of-a-volume-with-its-own-endpoint-network).

#### Create the Volume

1. Create a StorageClass with the `endpointNetwork` parameter. The value is a Multus NetworkAttachmentDefinition in `<NAMESPACE>/<NAME>` format.

    ```yaml
    kind: StorageClass
    apiVersion: storage.k8s.io/v1
    metadata:
      name: longhorn-rwx-net-a
    provisioner: driver.longhorn.io
    allowVolumeExpansion: true
    reclaimPolicy: Delete
    volumeBindingMode: Immediate
    parameters:
      numberOfReplicas: "3"
      staleReplicaTimeout: "2880"
      endpointNetwork: kube-system/demo-192-168-0-0
    ```

2. Create a PVC with the `ReadWriteMany` access mode and the StorageClass.

    ```yaml
    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: rwx-net-a
    spec:
      accessModes:
        - ReadWriteMany
      storageClassName: longhorn-rwx-net-a
      resources:
        requests:
          storage: 1Gi
    ```

3. Get the name of the Longhorn volume. The following steps use it as `<VOLUME>`.

    ```bash
    kubectl get pvc rwx-net-a -o jsonpath='{.spec.volumeName}'
    ```

If the PVC stays `Pending`, check its events. Longhorn does not create the volume when the network is not in `<NAMESPACE>/<NAME>` format or when the PVC is not `ReadWriteMany`. A `ProvisioningFailed` event shows the reason.

#### Start the Share Manager

Longhorn starts the Share Manager of an RWX volume when the volume's Longhorn VolumeAttachment has an attachment ticket of the type `csi-attacher`. Normally, the Longhorn CSI driver adds this ticket when a pod uses the PVC. Because the driver refuses to attach a volume with its own endpoint network, the platform that manages the NFS clients has to add the ticket instead.

To start the Share Manager, add a ticket. Replace `<TICKET>` with an ID of your choice and `<NODE>` with the name of a Longhorn node.

```bash
kubectl -n longhorn-system patch volumeattachments.longhorn.io <VOLUME> --type merge -p '
{"spec":{"attachmentTickets":{"<TICKET>":{
  "id":"<TICKET>","type":"csi-attacher","nodeID":"<NODE>",
  "parameters":{"disableFrontend":"false"}}}}}'
```

To stop the Share Manager, unmount the volume on all clients, and then remove the ticket.

```bash
kubectl -n longhorn-system patch volumeattachments.longhorn.io <VOLUME> --type json \
  -p '[{"op":"remove","path":"/spec/attachmentTickets/<TICKET>"}]'
```

#### Check the Endpoint Network

After the Share Manager starts, check that it is reachable on the endpoint network.

1. Check which network the volume uses.

    ```bash
    kubectl -n longhorn-system get volumes.longhorn.io <VOLUME> -o jsonpath='{.status.endpointNetwork}'
    ```

    The output is the network from the StorageClass. For an RWX volume without its own network, the same field shows the network from the setting.

2. Check that the Share Manager pod has an address on the network. The `EndpointNetworkReady` condition of the volume is `True` when it does. For the other states, see [Volume Conditions](../../../nodes-and-volumes/volumes/volume-conditions).

    ```bash
    kubectl -n longhorn-system get volumes.longhorn.io <VOLUME> \
      -o jsonpath='{range .status.conditions[?(@.type=="EndpointNetworkReady")]}{.status} {.reason} {.message}{"\n"}{end}'
    ```

3. Get the address that clients mount. Longhorn publishes the address of the Share Manager in the Endpoints object named after the volume.

    ```bash
    kubectl -n longhorn-system get endpoints <VOLUME> -o jsonpath='{.subsets[0].addresses[0].ip}'
    ```

    Use this address instead of `status.shareEndpoint` of the volume, which contains a cluster DNS name that clients outside the cluster cannot resolve.

#### Mount the Volume

Mount the volume from a machine that is on the endpoint network and has an NFSv4 client installed. Replace `<ADDRESS>` with the Share Manager address from the volume's Endpoints object.

```bash
mount -t nfs -o vers=4.1 <ADDRESS>:/<VOLUME> /mnt/<VOLUME>
```

#### Limitations of a Volume With Its Own Endpoint Network

- A pod cannot use the volume through its PVC. The Longhorn CSI plugin is connected only to the network from the setting, so the CSI driver refuses to attach the volume. The pod stays in `ContainerCreating` and shows a `FailedAttachVolume` event:

    ```
    volume <VOLUME> uses endpoint network <NAMESPACE>/<NAME> and cannot be mounted by the Longhorn CSI driver; mount it from a client on that network
    ```

- You cannot change or remove the endpoint network after the volume is created.
- Longhorn does not check that the NetworkAttachmentDefinition exists. If the name is wrong, the Share Manager pod stays in `ContainerCreating`, and the `EndpointNetworkReady` condition is `False` with the reason `ShareManagerNotRunning`. The events of the pod `share-manager-<VOLUME>` show the cause. To recover, do one of the following:
    - Create a NetworkAttachmentDefinition with that namespace and name.
    - Delete the volume, and create it again with a StorageClass that has the correct network.
- The Share Manager gets a new address each time its pod is recreated, for example after a node failure. The new pod is on the same network, but existing mounts still point to the old address. Clients have to look up the new address in the Endpoints object and mount the volume again. Before you delete the pod yourself, unmount the volume on the clients. Otherwise, the unmount hangs because the old address no longer responds.
- A migratable RWX volume cannot have its own endpoint network.

# Limitation

When an RWX volume is attached with the endpoint network, the NFS mount point connection must be re-established when the CSI plugin pod restarts. Longhorn provides the [Automatically Delete Workload Pod when The Volume Is Detached Unexpectedly](../../../references/settings#automatically-delete-workload-pod-when-the-volume-is-detached-unexpectedly) setting, which automatically deletes RWX volume workload pods when the CSI plugin pod restarts. However, the workload pod's NFS mount point could become unresponsive when the setting is disabled or the pod is not managed by a controller. In such cases, you must manually restart the CSI plugin pod.

For more information, see [Storage Network Support for Read-Write-Many (RWX) Volume](../../../../archives/1.7.0/important-notes/#storage-network-support-for-read-write-many-rwx-volumes) in Important Notes.

# History
- [Original Feature Request (since v1.3.0)](https://github.com/longhorn/longhorn/issues/2285)
- [[FEATURE] Support storage network for RWX volumes (since v1.7.0)](https://github.com/longhorn/longhorn/issues/8184)
- [[FEATURE] Storage network with V2 data engine (since v1.9.0)](https://github.com/longhorn/longhorn/issues/6450)
- [[FEATURE] Support extra network interface (not only storage network) on the share manager pod (since v1.11.0)](https://github.com/longhorn/longhorn/issues/10269)
- [[FEATURE] Support a per-volume endpoint network for RWX Share Managers (since v1.14.0)](https://github.com/longhorn/longhorn/issues/13695)
