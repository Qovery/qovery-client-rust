# TerraformResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**warnings** | Option<[**Vec<models::ServiceEditWarning>**](ServiceEditWarning.md)> | Non-blocking problems found while applying a service edit. Only present on the response of an edit, and only when there is at least one warning. The edit itself is saved.  | [optional]
**name** | **String** | name is case insensitive | 
**description** | Option<**String**> |  | [optional]
**timeout_sec** | **i32** |  | [default to 600]
**auto_deploy** | **bool** |  | 
**auto_preview** | Option<**bool**> |  | [optional]
**build_settings_editable** | Option<**bool**> |  | [optional]
**build_settings** | Option<[**models::BuildSettings**](BuildSettings.md)> |  | [optional]
**auto_deploy_config** | Option<[**models::TerraformAutoDeployConfig**](TerraformAutoDeployConfig.md)> |  | [optional]
**terraform_files_source** | Option<[**models::TerraformFilesSource**](TerraformFilesSource.md)> |  | [optional]
**icon_uri** | **String** | Icon URI representing the terraform service. | 
**service_type** | [**models::ServiceTypeEnum**](ServiceTypeEnum.md) |  | 
**terraform_variables_source** | [**models::TerraformVariablesSourceResponse**](TerraformVariablesSourceResponse.md) |  | 
**engine** | [**models::TerraformEngineEnum**](TerraformEngineEnum.md) |  | 
**backend** | [**models::TerraformBackend**](TerraformBackend.md) |  | 
**provider_version** | [**models::TerraformProviderVersion**](TerraformProviderVersion.md) |  | 
**job_resources** | [**models::TerraformJobResourcesResponse**](TerraformJobResourcesResponse.md) |  | 
**node_pool** | Option<**String**> | Karpenter node pool the service runs on, in lowercase. `null` means automatic: Qovery picks the pool. It is the `karpenter.sh/nodepool` entry of the advanced setting `deployment.affinity.node.required`. A value set through that setting can be a name that `GET /organization/{organizationId}/cluster/{clusterId}/nodePools` doesn't list.  | [optional]
**environment** | [**models::ReferenceObject**](ReferenceObject.md) |  | 
**use_cluster_credentials** | **bool** |  | 
**action_extra_arguments** | [**std::collections::HashMap<String, Vec<String>>**](Vec.md) | The key represent the action command name i.e: \"plan\" The value represent the extra arguments to pass to this command  i.e: {\"apply\", [\"-lock=false\"]} is going to prepend `-lock=false` to terraform apply commands | 
**dockerfile_fragment** | Option<[**models::TerraformResponseAllOfDockerfileFragment**](TerraformResponseAllOfDockerfileFragment.md)> |  | [optional]
**blueprint_id** | Option<**uuid::Uuid**> | The blueprint ID the service has been created from  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


