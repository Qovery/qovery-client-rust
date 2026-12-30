# ClusterKubernetesUpgradeStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**distribution** | [**models::KubernetesDistributionEnum**](KubernetesDistributionEnum.md) |  | 
**observed_version** | Option<**String**> | Kubernetes version the cluster's nodes report, the lowest one when they differ. Null until Qovery has a report of the cluster's nodes, or when `distribution` is `UNSUPPORTED`. | [optional]
**reported_at** | Option<**String**> | When Qovery last received the report of the cluster's nodes and etcd snapshots, refreshed about every 10 minutes. Null when it never did. | [optional]
**last_successful_s3_snapshot** | Option<[**models::ClusterEtcdSnapshot**](ClusterEtcdSnapshot.md)> |  | [optional]
**last_snapshot** | Option<[**models::ClusterEtcdSnapshot**](ClusterEtcdSnapshot.md)> |  | [optional]
**available** | **bool** | True when `POST /cluster/{clusterId}/upgrade` starts or resumes an upgrade of this cluster now, to `next_version`. | 
**reason** | [**models::KubernetesUpgradeAvailabilityReasonEnum**](KubernetesUpgradeAvailabilityReasonEnum.md) |  | 
**reason_message** | Option<**String**> | A message for people: what `reason` means for this cluster and what to do. May be null when `available` is true. | [optional]
**next_version** | Option<**String**> | Full RKE2 version an upgrade goes to: the release Qovery offers for the next Kubernetes minor version or, when the call resumes `current_upgrade`, that upgrade's own `target_version`. Null when `available` is false. | [optional]
**current_upgrade** | Option<[**models::KubernetesUpgrade**](KubernetesUpgrade.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


