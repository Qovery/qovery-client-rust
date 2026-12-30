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
**stop_reason** | Option<[**models::KubernetesUpgradeStopReasonEnum**](KubernetesUpgradeStopReasonEnum.md)> | Why the upgrade stopped, or why Qovery no longer continues it by itself. Null otherwise. An upgrade finished outside Qovery and closed (see `can_resume`) keeps its last run's reason, which may be null. | [optional]
**stop_message** | Option<**String**> | A message for people, Qovery's own text: what stopped the upgrade and what to do. Never a pod or Job log, or an error text from RKE2. Null when `stop_reason` is null, except for an upgrade finished outside Qovery and closed (see `can_resume`). For such an upgrade, the message replaces the last run's: it says why Qovery closed the upgrade, whatever `stop_reason` is, and that the nodes Qovery cordoned stay cordoned until a person uncordons them. Qovery lifts no cordon when it closes an upgrade. | [optional]
**stopped_node** | Option<**String**> | Name of the node the last run stopped at. It stays cordoned when the run cordoned it or when it was already cordoned: Qovery uncordons only a node it cordoned itself. When a check refused to release it, or when the add-ons didn't settle after it came back, Qovery left it as it was. Null unless `state` is `STOPPED_AT_NODE`. | [optional]
**pre_upgrade_snapshot** | Option<[**models::ClusterEtcdSnapshot**](ClusterEtcdSnapshot.md)> |  | [optional]
**nodes** | Option<[**Vec<models::KubernetesUpgradeNode>**](KubernetesUpgradeNode.md)> | The cluster's nodes, in upgrade order, control plane nodes first, then workers. | [optional]
**can_resume** | Option<**bool**> | True when the upgrade can be resumed: it is stopped or paused, or Qovery lost contact with its run. `POST /cluster/{clusterId}/upgrade` then resumes it to its own `target_version`, when `available` is true. False once the upgrade is closed: it succeeded, it is `STOPPED_BEFORE_NODES` with every node still on `source_version` (`ENGINE_TOO_OLD` included), or it was finished outside Qovery. A `PAUSED`, `STOPPED_AT_NODE`, `STOPPED_BEFORE_NODES` or `DRIVER_LOST` upgrade was finished outside Qovery when the cluster's latest report of its nodes, received after the upgrade's last run ended (`reported_at` later than `finished_at`), shows every node on the minor version of `target_version` and at least one on another release of it: a person finished it by hand, for example on another patch. Qovery judges on that report, not on the upgrade's own `nodes`. When every node runs exactly `target_version`, the upgrade isn't closed: a resume does the final checks and cleanup. Once the upgrade is closed, `reason` and `next_version` follow the normal rules again: the same call starts a new upgrade, to the next minor version, unless `reason` says why not, such as `LATEST`. | [optional]
**auto_continues** | Option<**i32**> | How many times Qovery resumed this upgrade by itself after a paused run, at most 10. Qovery doesn't continue an upgrade by itself after a stop, after it lost contact with a run, after a paused run that made no progress (`NO_PROGRESS`), or once the upgrade is closed (see `can_resume`). | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


