# AllowedTrafficSourceRemovedResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::AllowedTrafficSourceKind**](AllowedTrafficSourceKind.md) |  | 
**id** | **uuid::Uuid** | The environment's or the project's id. | 
**name** | Option<**String**> | The environment's or the project's name. Null when the caller can't view the source. | 
**visible** | **bool** | Whether the caller can view the source. When false, `name` is still sent, as `null`. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


