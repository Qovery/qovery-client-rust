# GitRepositoryBuildSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcome** | [**models::GitRepositoryBuildSettingsOutcomeEnum**](GitRepositoryBuildSettingsOutcomeEnum.md) |  | 
**framework** | Option<[**models::GitRepositoryFrameworkDetection**](GitRepositoryFrameworkDetection.md)> | The frontend framework. Present only when `outcome` is `ANALYZED`. | [optional]
**output_directory** | Option<[**models::GitRepositoryOutputDirectoryDetection**](GitRepositoryOutputDirectoryDetection.md)> | The folder of the static files. Present only when `outcome` is `ANALYZED`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


