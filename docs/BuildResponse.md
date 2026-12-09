# BuildResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**kind** | [**models::ServiceKindEnum**](ServiceKindEnum.md) | Always `BUILD`. | 
**name** | **String** | Name of the Build, unique within the project. | 
**project** | [**models::ReferenceObject**](ReferenceObject.md) | The project the Build belongs to. | 
**cluster_id** | **uuid::Uuid** | The Build's home cluster, set at create and read-only since. | 
**git_repository** | [**models::ContainerGitRepositorySourceResponse**](ContainerGitRepositorySourceResponse.md) | The Git repository and the Dockerfile that the Build builds. | 
**build_settings** | [**models::BuildSettings**](BuildSettings.md) | The Build's build settings. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


