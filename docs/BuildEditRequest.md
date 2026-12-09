# BuildEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::ServiceKindEnum**](ServiceKindEnum.md) | Always `BUILD`. | 
**name** | **String** | Name of the Build, unique within the project. | 
**git_repository** | [**models::ContainerGitRepositorySourceRequest**](ContainerGitRepositorySourceRequest.md) | The Git repository and the Dockerfile that the Build builds. It replaces the stored ones. | 
**build_settings** | Option<[**models::BuildSettings**](BuildSettings.md)> | When sent, it replaces all stored values: omitted properties take their defaults, they are not merged. When not sent, the stored values are kept.  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


