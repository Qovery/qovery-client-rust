# BuildRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::ServiceKindEnum**](ServiceKindEnum.md) | Always `BUILD`. | 
**name** | **String** | Name of the Build, unique within the project. | 
**cluster_id** | **uuid::Uuid** | The Build's home cluster: Qovery pushes the Build's images to this cluster's registry. It must be a cluster of the project's organization. Set at create only: it is read-only on edit.  | 
**git_repository** | [**models::ContainerGitRepositorySourceRequest**](ContainerGitRepositorySourceRequest.md) | The Git repository and the Dockerfile that the Build builds. | 
**build_settings** | Option<[**models::BuildSettings**](BuildSettings.md)> | When sent, it replaces all values: omitted properties take their defaults, they are not merged. When not sent, the defaults of a new application are used.  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


