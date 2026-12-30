# GitRepositoryBuildPresetDetection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**models::BuildSettingDetectionStatusEnum**](BuildSettingDetectionStatusEnum.md) |  | 
**value** | Option<[**models::FrontendBuildPresetEnum**](FrontendBuildPresetEnum.md)> | The build preset detected. Set only when `status` is `DETECTED`. | [optional]
**source_path** | Option<**String**> | Path of the file that `status` is about, relative to the root of the repository, with no leading slash. Absent when no file was read, except for `FILE_NOT_FOUND`: it is then the last path looked up, the `package.json` in `root_path` after the fallback. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


