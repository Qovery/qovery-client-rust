# BlueprintDetailsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | 
**name** | **String** |  | 
**catalog_url** | **String** | URL to the blueprint catalog entry | 
**tag** | **String** |  | 
**environment_id** | **uuid::Uuid** |  | 
**service_type** | **ServiceType** | Type of the underlying service backing this blueprint. `STACK` for a stack: its services are in `members`. (enum: HELM, TERRAFORM, STACK) | 
**service_id** | Option<**uuid::Uuid**> | The service the dispatch produced. Null while the dispatch is still running, and null if it failed. Always null for a stack. | 
**latest_deployment** | Option<[**models::BlueprintDeploymentStatusResponse**](BlueprintDeploymentStatusResponse.md)> | Latest dispatch for this blueprint. Null if it was never dispatched. | 
**kind** | Option<**Kind**> | The kind the blueprint's manifest declares. Absent on API servers older than stacks: read it as `ServiceBlueprint`. (enum: ServiceBlueprint, StackBlueprint) | [optional]
**members** | Option<[**Vec<models::BlueprintStackMemberResponse>**](BlueprintStackMemberResponse.md)> | A stack's members in stage order, the order they deploy in. Empty for a `ServiceBlueprint`, absent on API servers older than stacks. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


