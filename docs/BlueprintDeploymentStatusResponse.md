# BlueprintDeploymentStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | 
**execution_id** | **String** | Engine execution identifier for this dispatch. For a stack: the execution running now, a member's dispatch while `phase` is `CREATING_MEMBERS`, then the stages' deployment. Once the stack deployment ends, the last one that ran. On a redeploy with no member left to create, it holds the deployment request id until the first engine execution starts. | 
**status** | **Status** | Status of the dispatch. Only the states a blueprint dispatch can reach, which is a subset of the deployment statuses used elsewhere in the API. For a stack, only three of these values are sent: `DEPLOYING` while any phase runs (`CREATING_MEMBERS`, `DEPLOYING_STAGES` or `DELETING`); `RUNNING` once every stage is deployed (with `deploy=false`, once every member exists); `FAILED` when a phase fails, with `phase` and `failed_member` saying where. A stack never shows another value. A finished deletion leaves no stack: GET /blueprint/{blueprintId} returns 404. (enum: WAITING_RUNNING, DEPLOYING, RUNNING, FAILED, CANCELING, CANCELED, INTERNAL_ERROR) | 
**started_at** | **String** |  | 
**terminated_at** | Option<**String**> | When the dispatch reached a terminal state. Null while it is still running. | 
**error_message** | Option<**String**> | The engine's failure message. Null unless the dispatch failed. For a stack, the engine's message, or Qovery's own when the failure isn't the engine's. | 
**phase** | Option<**Phase**> | For a stack, the step the stack deployment is in, or the step it ended in. `CREATING_MEMBERS` dispatches the members. `DEPLOYING_STAGES` runs one deployment over the stages the stack owns, in order. `DELETING` deletes them in reverse order. Null for a `ServiceBlueprint`, absent on API servers older than stacks. (enum: CREATING_MEMBERS, DEPLOYING_STAGES, DELETING) | [optional]
**failed_member** | Option<**String**> | The `stage` of the member that failed, as in `members[].stage`. Null unless a stack deployment failed. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


