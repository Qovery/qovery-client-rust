# BlueprintResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | 
**catalog_url** | **String** | URL to the blueprint catalog entry | 
**tag** | **String** |  | 
**environment_id** | **uuid::Uuid** |  | 
**kind** | Option<**Kind**> | The kind the blueprint's manifest declares. Absent on API servers older than stacks: read it as `ServiceBlueprint`. (enum: ServiceBlueprint, StackBlueprint) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


