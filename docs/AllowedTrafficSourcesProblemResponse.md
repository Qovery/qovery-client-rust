# AllowedTrafficSourcesProblemResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | Option<**String**> | A URI that identifies the problem type. | [optional]
**title** | Option<**String**> | A short summary of the problem. | [optional]
**status** | Option<**i32**> | The HTTP status code. | [optional]
**detail** | Option<**String**> | All the error messages, joined. | [optional]
**instance** | Option<**String**> | The path of the request. | [optional]
**errors** | Option<[**Vec<models::AllowedTrafficSourceErrorResponse>**](AllowedTrafficSourceErrorResponse.md)> | The errors that concern the whole request, and every refused entry among those checked: after `TOO_MANY_SOURCES` no entry is checked, and after `NOT_AVAILABLE_YET` no added entry is, so fixing those can reveal more refused entries. Nothing was saved. Absent for a body that can't be read, for example an unknown `kind` or an id that is not a UUID. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


