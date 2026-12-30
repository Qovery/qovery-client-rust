# GitRepositoryOutputDirectoryDetection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**models::BuildSettingDetectionStatusEnum**](BuildSettingDetectionStatusEnum.md) |  | 
**value** | Option<**String**> | Absolute path in the final image that holds the static files, taken from the Dockerfile. Set only when `status` is `DETECTED`. | [optional]
**source_path** | Option<**String**> | Path of the file that `status` is about, relative to the root of the repository, with no leading slash. Absent when no file was read, except for `FILE_NOT_FOUND`: it is then the last path looked up for the Dockerfile. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


