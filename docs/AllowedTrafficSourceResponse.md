# AllowedTrafficSourceResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::AllowedTrafficSourceKind**](AllowedTrafficSourceKind.md) |  | 
**id** | **uuid::Uuid** | The environment's or the project's id. | 
**name** | Option<**String**> | The environment's or the project's name. Null when the caller can't view the source. | 
**visible** | **bool** | Whether the caller can view the source. When false, `name`, `project_id`, `project_name`, `cluster_id`, `cluster_name` and `environment_count_on_cluster` are still sent, as `null`; `kind`, `id`, `state` and `reason` keep their meaning. | 
**project_id** | Option<**uuid::Uuid**> | For an environment source the caller can view, the id of its project. Null otherwise. | 
**project_name** | Option<**String**> | For an environment source the caller can view, the name of its project. Null otherwise. | 
**cluster_id** | Option<**uuid::Uuid**> | For an environment source the caller can view, the id of its cluster, which differs from this environment's when `reason` is `NOT_ON_CLUSTER`. Null otherwise. | 
**cluster_name** | Option<**String**> | For an environment source the caller can view, the name of its cluster. Null otherwise. | 
**environment_count_on_cluster** | Option<**i32**> | For a project source the caller can view, the number of its environments on this environment's cluster now, preview environments and this environment excluded. Null otherwise. | 
**state** | [**models::EnvironmentNetworkIsolationStateEnum**](EnvironmentNetworkIsolationStateEnum.md) | Whether the entry is applied. The first rule that applies wins: 1. `NOT_APPLIED` with `NOT_ON_CLUSTER`: the source resolves to no namespace on this environment's cluster. 2. `NOT_APPLIED` with `ENVIRONMENT_STATUS`: the environment's status is `NOT_APPLIED` (isolation off, the cluster's off switch, a cluster kind that doesn't support isolation, apps discovered by ArgoCD). 3. `PENDING_REDEPLOY` with `CHANGED_SINCE_LAST_DEPLOY`, except while the sources are held back from the engine (the environment's reason is then `ENGINE_OUTDATED` or `ENGINE_VERSION_UNKNOWN`): every deploy or restart leaves them out, so rule 5 applies. 4. `APPLIED`, with a null `reason`: the environment's status is `APPLIED` (`BASE_POLICY_ONLY` included), so the last successful deploy or restart applied rules that hold this entry as it resolves now. 5. Otherwise the environment's state (`PENDING_REDEPLOY` or `UNKNOWN`), with `ENVIRONMENT_STATUS`.  The states under-report, never over-report: an entry says `APPLIED` only when the applied rules hold it.  | 
**reason** | Option<[**models::AllowedTrafficSourceReasonEnum**](AllowedTrafficSourceReasonEnum.md)> | Why the state is what it is. Null only with `APPLIED`. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


