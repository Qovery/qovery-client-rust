# BlueprintCreationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | 
**catalog_url** | **String** | URL to the blueprint catalog entry | 
**tag** | **String** |  | 
**environment_id** | **uuid::Uuid** |  | 
**deployment_id** | **uuid::Uuid** | Identifier of the dispatch started by this creation. Resolve its status with GET /blueprint/{blueprintId}, and match it against `latest_deployment.id` there to confirm that dispatch is this one rather than a later re-dispatch. For a stack: the stack deployment. It covers member creation and the deployment of every stage, and `latest_deployment.id` matches it. | 
**execution_id** | **String** | Engine execution identifier for this dispatch. For a stack: the first member's dispatch. Follow the stack with GET /blueprint/{blueprintId}, whose `latest_deployment.execution_id` is the execution running now. | 
**kind** | Option<**Kind**> | The kind the blueprint's manifest declares. Absent on API servers older than stacks: read it as `ServiceBlueprint`. (enum: ServiceBlueprint, StackBlueprint) | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


