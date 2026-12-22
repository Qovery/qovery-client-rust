# AllowedTrafficSourceErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | [**models::AllowedTrafficSourceErrorCode**](AllowedTrafficSourceErrorCode.md) |  | 
**index** | Option<**i32**> | Position of the entry in the request's `sources`, from 0. Null for `TOO_MANY_SOURCES` and `NOT_AVAILABLE_YET`, which concern the whole request. | 
**kind** | Option<[**models::AllowedTrafficSourceKind**](AllowedTrafficSourceKind.md)> | The entry's `kind` as sent. Null when `index` is null. | 
**id** | Option<**uuid::Uuid**> | The entry's `id` as sent. Null when `index` is null. | 
**message** | **String** | Text to show beside the entry, or above the list when `index` is null. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


