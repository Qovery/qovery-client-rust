# JobRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | name is case insensitive | 
**description** | Option<**String**> |  | [optional]
**cpu** | Option<**i32**> | unit is millicores (m). 1000m = 1 cpu | [optional][default to 500]
**memory** | Option<**i32**> | unit is MB. 1024 MB = 1GB | [optional][default to 512]
**gpu** | Option<**i32**> |  | [optional][default to 0]
**ephemeral_storage_in_gib** | Option<**i32**> | Ephemeral storage of the service in GiB. When omitted, the platform default is used. | [optional]
**max_nb_restart** | Option<**i32**> | Maximum number of restart allowed before the job is considered as failed 0 means that no restart/crash of the job is allowed  | [optional][default to 0]
**max_duration_seconds** | Option<**i32**> | Maximum number of seconds allowed for the job to run before killing it and mark it as failed  | [optional]
**auto_preview** | Option<**bool**> | Indicates if the 'environment preview option' is enabled for this container.   If enabled, a preview environment will be automatically cloned when `/preview` endpoint is called.   If not specified, it takes the value of the `auto_preview` property from the associated environment.  | [optional]
**port** | Option<**i32**> | Port where to run readiness and liveliness probes checks. The port will not be exposed externally | [optional]
**source** | Option<[**models::JobRequestAllOfSource**](JobRequestAllOfSource.md)> |  | [optional]
**cpu_architecture** | Option<[**models::CpuArchitectureEnum**](CpuArchitectureEnum.md)> | CPU architecture to run this service on. If null, the cluster default architecture is used. | [optional]
**node_pool** | Option<**String**> | Karpenter node pool the service runs on. `null` means automatic: Qovery picks the pool. - On create, leaving it out means automatic. On update, leaving it out keeps the current value, and `null` sets it back to automatic. - The value must be a pool listed by `GET /organization/{organizationId}/cluster/{clusterId}/nodePools` for the service's cluster, written exactly as listed; another value returns 400. It is checked on create, and on an update that changes `node_pool` or `gpu`. Only EKS clusters with Karpenter have pools. - The `gpu` pool is only for a service that requests a GPU (`gpu` above 0), and such a service can only use the `gpu` pool or `null`. - It is the `karpenter.sh/nodepool` entry of the advanced setting `deployment.affinity.node.required`: setting one changes the other.  | [optional]
**healthchecks** | [**models::Healthcheck**](Healthcheck.md) |  | 
**schedule** | Option<[**models::JobRequestAllOfSchedule**](JobRequestAllOfSchedule.md)> |  | [optional]
**auto_deploy** | Option<**bool**> | Specify if the job will be automatically updated after receiving a new image tag or a new commit according to the source type.  The new image tag shall be communicated via the \"Auto Deploy job\" endpoint https://api-doc.qovery.com/#tag/Jobs/operation/autoDeployJobEnvironments  | [optional]
**annotations_groups** | Option<[**Vec<models::ServiceAnnotationRequest>**](ServiceAnnotationRequest.md)> |  | [optional]
**labels_groups** | Option<[**Vec<models::ServiceLabelRequest>**](ServiceLabelRequest.md)> |  | [optional]
**icon_uri** | Option<**String**> | Icon URI representing the job. | [optional]
**build_settings** | Option<[**models::BuildSettings**](BuildSettings.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


