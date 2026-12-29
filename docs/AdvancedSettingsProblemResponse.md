# AdvancedSettingsProblemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | Option<**String**> | A URI that identifies the problem type. | [optional]
**title** | Option<**String**> | A short summary of the problem. | [optional]
**status** | Option<**i32**> | The HTTP status code. | [optional]
**detail** | Option<**String**> | Why nothing was saved. Always present. | [optional]
**instance** | Option<**String**> | The path of the request. | [optional]
**errors** | Option<[**Vec<models::AdvancedSettingsErrorResponse>**](AdvancedSettingsErrorResponse.md)> | The refused keys, sorted by key, the errors that concern no single key first. Absent for a refusal outside the advanced settings checks, and on a 503. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


