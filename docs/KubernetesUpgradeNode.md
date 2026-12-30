# KubernetesUpgradeNode

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | Option<**String**> | Kubernetes name of the node. | [optional]
**role** | Option<**Role**> | CONTROL_PLANE for a node that runs the control plane and etcd. Control plane nodes are upgraded first, one at a time, cordoned but not drained. WORKER for a node that runs neither. Workers are upgraded next, one at a time, drained first. (enum: CONTROL_PLANE, WORKER) | [optional]
**version_before** | Option<**String**> | Kubernetes version the node ran before the upgrade. Null when unknown. | [optional]
**version_now** | Option<**String**> | Kubernetes version the node reported last. Null when unknown. | [optional]
**state** | Option<[**models::KubernetesUpgradeNodeStateEnum**](KubernetesUpgradeNodeStateEnum.md)> |  | [optional]
**started_at** | Option<**String**> | When Qovery started upgrading the node. Null while the node waits. | [optional]
**finished_at** | Option<**String**> | When the node's upgrade ended, back or stopped. Null until then. | [optional]
**last_heartbeat_at** | Option<**String**> | Last time Qovery saw the node's heartbeat, its Lease in `kube-node-lease`, renewed during the upgrade. Null before Qovery checked it. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


