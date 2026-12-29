# LifecycleJobResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**warnings** | Option<[**Vec<models::ServiceEditWarning>**](ServiceEditWarning.md)> | Non-blocking problems found while applying a service edit. Only present on the response of an edit, and only when there is at least one warning. The edit itself is saved.  | [optional]
**environment** | [**models::ReferenceObject**](ReferenceObject.md) |  | 
**build_settings** | Option<[**models::BuildSettings**](BuildSettings.md)> |  | [optional]
**maximum_cpu** | **i32** | Maximum cpu that can be allocated to the job based on organization cluster configuration. unit is millicores (m). 1000m = 1 cpu | 
**maximum_memory** | **i32** | Maximum memory that can be allocated to the job based on organization cluster configuration. unit is MB. 1024 MB = 1GB | 
**maximum_gpu** | **i32** | Maximum memory that can be allocated to the job based on organization cluster configuration. unit is MB. 1024 MB = 1GB | [default to 0]
**name** | **String** | name is case insensitive | 
**description** | Option<**String**> |  | [optional]
**cpu** | **i32** | unit is millicores (m). 1000m = 1 cpu | 
**memory** | **i32** | unit is MB. 1024 MB = 1GB | 
**gpu** | **i32** |  | [default to 0]
**ephemeral_storage_in_gib** | Option<**i32**> | Ephemeral storage of the service in GiB. When omitted, the platform default is used. | [optional]
**cpu_architecture** | Option<[**models::CpuArchitectureEnum**](CpuArchitectureEnum.md)> | CPU architecture this service runs on. If null, the cluster default architecture is used. | [optional]
**node_pool** | Option<**String**> | Karpenter node pool the service runs on, in lowercase. `null` means automatic: Qovery picks the pool. It is the `karpenter.sh/nodepool` entry of the advanced setting `deployment.affinity.node.required`. A value set through that setting can be a name that `GET /organization/{organizationId}/cluster/{clusterId}/nodePools` doesn't list.  | [optional]
**max_nb_restart** | Option<**i32**> | Maximum number of restart allowed before the job is considered as failed 0 means that no restart/crash of the job is allowed  | [optional]
**max_duration_seconds** | Option<**i32**> | Maximum number of seconds allowed for the job to run before killing it and mark it as failed  | [optional]
**auto_preview** | **bool** | Indicates if the 'environment preview option' is enabled for this container.   If enabled, a preview environment will be automatically cloned when `/preview` endpoint is called.   If not specified, it takes the value of the `auto_preview` property from the associated environment.  | 
**port** | Option<**i32**> | Port where to run readiness and liveliness probes checks. The port will not be exposed externally | [optional]
**source** | [**models::BaseJobResponseAllOfSource**](BaseJobResponseAllOfSource.md) |  | 
**healthchecks** | [**models::Healthcheck**](Healthcheck.md) |  | 
**auto_deploy** | Option<**bool**> | Specify if the job will be automatically updated after receiving a new image tag or a new commit according to the source type.  The new image tag shall be communicated via the \"Auto Deploy job\" endpoint https://api-doc.qovery.com/#tag/Jobs/operation/autoDeployJobEnvironments  | [optional]
**icon_uri** | **String** | Icon URI representing the job. | 
**service_type** | [**models::ServiceTypeEnum**](ServiceTypeEnum.md) |  | 
**job_type** | [**models::JobTypeEnum**](JobTypeEnum.md) |  | 
**schedule** | [**models::LifecycleJobResponseAllOfSchedule**](LifecycleJobResponseAllOfSchedule.md) |  | 
**annotations_groups** | Option<[**Vec<models::OrganizationAnnotationsGroupResponse>**](OrganizationAnnotationsGroupResponse.md)> |  | [optional]
**labels_groups** | Option<[**Vec<models::OrganizationLabelsGroupResponse>**](OrganizationLabelsGroupResponse.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


