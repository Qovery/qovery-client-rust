# BlueprintStackListDeployment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** | The stack deployment, as `latest_deployment.id` on GET /blueprint/{blueprintId}. | 
**execution_id** | **String** | Engine execution identifier, as `latest_deployment.execution_id` on GET /blueprint/{blueprintId}: the execution running now, or the last one that ran once the deployment ends. While the stages' deployment waits for its first engine execution, it holds that deployment request's id. | 
**status** | **Status** | `DEPLOYING` while any phase runs. `RUNNING` once every stage is deployed (with `deploy=false`, once every member exists). `FAILED` when a phase fails, with `phase` and `failed_member` saying where. (enum: DEPLOYING, RUNNING, FAILED) | 
**phase** | **Phase** | The step the deployment is in, or the step it ended in. `CREATING_MEMBERS` creates the members, `DEPLOYING_STAGES` deploys the stages in order, `DELETING` deletes them in reverse order. (enum: CREATING_MEMBERS, DEPLOYING_STAGES, DELETING) | 
**failed_member** | Option<**String**> | The stage name of the first member that failed, as in `members[].stage`. Null unless `status` is `FAILED`, and null on a failure no member caused. | [optional]
**started_at** | **String** |  | 
**terminated_at** | Option<**String**> | When the deployment ended. Null while it runs. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


