# ClusterDeploymentHistory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identifier** | [**models::ClusterDeploymentHistoryIdentifier**](ClusterDeploymentHistoryIdentifier.md) |  | 
**auditing_data** | [**models::ClusterDeploymentHistoryAuditingData**](ClusterDeploymentHistoryAuditingData.md) |  | 
**status** | [**models::StateEnum**](StateEnum.md) |  | 
**action_status** | [**models::DeploymentHistoryActionStatus**](DeploymentHistoryActionStatus.md) |  | 
**trigger_action** | [**models::DeploymentHistoryTriggerAction**](DeploymentHistoryTriggerAction.md) |  | 
**operation** | **Operation** | OPERATOR_UPDATE for a Qovery Operator update, KUBERNETES_UPGRADE for a run of a Kubernetes upgrade of an on-premise cluster (see `GET /cluster/{clusterId}/kubernetesUpgradeStatus`), CLUSTER for any other cluster deployment, stop, or delete. Deployments recorded before this field existed read as CLUSTER. (enum: CLUSTER, OPERATOR_UPDATE, KUBERNETES_UPGRADE) | 
**is_dry_run** | **bool** |  | 
**reason** | **Reason** |  (enum: UNSPECIFIED, MAINTENANCE) | 
**total_duration** | Option<**String**> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


