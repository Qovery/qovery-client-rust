# AdvancedSettingsConflictProblemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | Option<**String**> | A URI that identifies the problem type. | [optional]
**title** | Option<**String**> | A short summary of the problem. | [optional]
**status** | Option<**i32**> | The HTTP status code. | [optional]
**detail** | Option<**String**> | Why nothing was saved. Always present. | [optional]
**instance** | Option<**String**> | The path of the request. | [optional]
**conflicts** | Option<[**Vec<models::AdvancedSettingsConflictResponse>**](AdvancedSettingsConflictResponse.md)> | Every key of `expected` in conflict, sorted by key. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


