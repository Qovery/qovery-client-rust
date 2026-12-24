# BlueprintStackListMember

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stage** | **String** | The stage name in the stack's manifest. | 
**service_type** | **ServiceType** | Type of the member's service. `PUBLISHER` publishes one folder of a Build's image into the stack's bucket; no environment, status or deployment stage listing returns its service. (enum: HELM, TERRAFORM, PUBLISHER) | 
**service_id** | Option<**uuid::Uuid**> | The member's service. Null until the member's service exists. | 
**blueprint_id** | Option<**uuid::Uuid**> | The member's own blueprint. Null for a `PUBLISHER`. | 
**tag** | Option<**String**> | The member's catalog tag, pinned by the stack to an exact version. Null for a `PUBLISHER`. | 
**status** | Option<[**models::StateEnum**](StateEnum.md)> | The member's status in the environment's latest deployment. Null when its service doesn't exist or has never been deployed. `QUEUED` while the stack's deployment runs and the member hasn't started in it. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


