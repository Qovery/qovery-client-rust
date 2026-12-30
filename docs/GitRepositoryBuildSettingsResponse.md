# GitRepositoryBuildSettingsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcome** | [**models::GitRepositoryBuildSettingsOutcomeEnum**](GitRepositoryBuildSettingsOutcomeEnum.md) |  | 
**build_preset** | Option<[**models::GitRepositoryBuildPresetDetection**](GitRepositoryBuildPresetDetection.md)> | The build tool or meta-framework that builds the application, such as Vite or Next.js. Present only when `outcome` is `ANALYZED`. | [optional]
**framework** | Option<[**models::GitRepositoryFrameworkDetection**](GitRepositoryFrameworkDetection.md)> | The UI framework the application is written with, such as React or Vue. It is read from the same `package.json` as `build_preset`: both have the same `source_path`, and the same `status` unless one is `DETECTED` and the other `NOT_RECOGNIZED`. Present only when `outcome` is `ANALYZED`. | [optional]
**output_directory** | Option<[**models::GitRepositoryOutputDirectoryDetection**](GitRepositoryOutputDirectoryDetection.md)> | The folder of the static files. Present only when `outcome` is `ANALYZED`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


