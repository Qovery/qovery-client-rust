# BlueprintStackMemberResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stage** | **String** | The stage name in the stack's manifest. | 
**service_type** | **ServiceType** | Type of the member's service. `PUBLISHER` publishes one folder of a Build's image into the stack's bucket. No environment, status or deployment stage listing returns a `PUBLISHER` service. (enum: HELM, TERRAFORM, PUBLISHER) | 
**service_id** | Option<**uuid::Uuid**> | The member's service. Null until it is created. | 
**blueprint_id** | Option<**uuid::Uuid**> | The member's own blueprint. Null for a `PUBLISHER`. A member can't be deployed, updated, upgraded or deleted alone: those calls on its blueprint return 400, naming the stack. | 
**tag** | Option<**String**> | The member's catalog tag, pinned by the stack to an exact version. Null for a `PUBLISHER`. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


