# GitRepositoryBuildSettingsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | [**models::GitProviderEnum**](GitProviderEnum.md) |  | 
**url** | **String** | The repository's https URL. | 
**git_token_id** | Option<**uuid::Uuid**> | Id of the organization's Git token that reads the repository. Null or omitted: the repository is read with the caller's own Git account, or as a public repository on github.com, gitlab.com or bitbucket.org. | [optional]
**branch** | **String** | Name of the branch to read. | 
**root_path** | Option<**String**> | The application's folder in the repository. The default is the root of the repository. | [optional][default to /]
**dockerfile_path** | Option<**String**> | Path of the Dockerfile, relative to `root_path`. | [optional][default to Dockerfile]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


