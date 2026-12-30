# KubernetesUpgrade

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**uuid::Uuid**> | Identifier of the upgrade, the same across all its runs. | [optional]
**state** | Option<[**models::KubernetesUpgradeStateEnum**](KubernetesUpgradeStateEnum.md)> |  | [optional]
**source_version** | Option<**String**> | Kubernetes version every node ran when the upgrade started. | [optional]
**target_version** | Option<**String**> | Kubernetes version the upgrade installs. A resume always goes to this version. | [optional]
**started_at** | Option<**String**> | When the upgrade's first run started. | [optional]
**finished_at** | Option<**String**> | When the upgrade's last run ended. Null while a run is in progress. | [optional]
**stop_reason** | Option<[**models::KubernetesUpgradeStopReasonEnum**](KubernetesUpgradeStopReasonEnum.md)> | Why the upgrade stopped, or why Qovery no longer continues it by itself. Null otherwise. | [optional]
**stop_message** | Option<**String**> | A message for people, Qovery's own text: what stopped the upgrade and what to do. Never a pod or Job log, or an error text from RKE2. Null when `stop_reason` is null. | [optional]
**stopped_node** | Option<**String**> | Name of the node the last run stopped at. It stays cordoned when the run had cordoned it; when a check refused to release it, or when the add-ons didn't settle after it came back, Qovery left it as it was. Null unless `state` is `STOPPED_AT_NODE`. | [optional]
**pre_upgrade_snapshot** | Option<[**models::ClusterEtcdSnapshot**](ClusterEtcdSnapshot.md)> |  | [optional]
**nodes** | Option<[**Vec<models::KubernetesUpgradeNode>**](KubernetesUpgradeNode.md)> | The cluster's nodes, in upgrade order, control plane nodes first, then workers. | [optional]
**can_resume** | Option<**bool**> | True when the upgrade can be resumed: it is stopped or paused, or Qovery lost contact with its run. `POST /cluster/{clusterId}/upgrade` then resumes it to its own `target_version`, when `available` is true. False once the upgrade is closed: it succeeded, or it is `STOPPED_BEFORE_NODES` with every node still on `source_version` (`ENGINE_TOO_OLD` included). The same call then starts a new upgrade. | [optional]
**auto_continues** | Option<**i32**> | How many times Qovery resumed this upgrade by itself after a paused run, at most 10. Qovery doesn't continue an upgrade by itself after a stop, after it lost contact with a run, or after a paused run that made no progress (`NO_PROGRESS`). | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


