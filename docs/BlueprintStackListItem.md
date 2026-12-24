# BlueprintStackListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** | The stack's id: the `blueprintId` that GET and DELETE /blueprint/{blueprintId} and POST /blueprint/{blueprintId}/deploy take. | 
**name** | **String** |  | 
**icon_uri** | **String** | The icon the stack was created with. | 
**tag** | **String** | The stack's catalog tag. | 
**members** | [**Vec<models::BlueprintStackListMember>**](BlueprintStackListMember.md) | The stack's members in stage order, the order they deploy in. | 
**latest_deployment** | Option<[**models::BlueprintStackListDeployment**](BlueprintStackListDeployment.md)> | The stack's latest deployment, as `latest_deployment` on GET /blueprint/{blueprintId} without its error message. Null when the stack has no deployment. | [optional]
**site** | Option<[**models::BlueprintStackListSite**](BlueprintStackListSite.md)> | The site the stack publishes. Null for a stack with no `PUBLISHER` member. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


