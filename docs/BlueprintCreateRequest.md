# BlueprintCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Display name for the service | 
**tag** | **String** | Catalog tag identifying the blueprint version | 
**icon** | **String** | Icon URL for the service | 
**variables** | Option<[**Vec<models::BlueprintVariableRequest>**](BlueprintVariableRequest.md)> | Variable overrides for the blueprint | [optional][default to []]
**spec_overrides** | Option<[**models::BlueprintSpecOverrides**](BlueprintSpecOverrides.md)> |  | [optional]
**kind** | Option<**Kind**> | The kind of blueprint the caller expects at `tag`. It is an acknowledgement and never trusted: the API reads the kind from the manifest it fetches for `tag`, and a different value returns 400 before anything is written. Absent means `ServiceBlueprint`, so a stack tag sent without `kind` returns 400: a client that doesn't know stacks can't create one. For a `StackBlueprint`, `variables` holds the stack's inputs only: an input the stack wires from an earlier stage returns 400, and so does a non-null `spec_overrides`. Stacks are enabled per organization: elsewhere a stack tag returns 403. (enum: ServiceBlueprint, StackBlueprint) | [optional]
**stage_sources** | Option<[**Vec<models::BlueprintStageSourceRequest>**](BlueprintStageSourceRequest.md)> | The Build of each stage of the stack whose manifest says `source: Build`, exactly one entry per such stage. An unknown stage, a stage that isn't a Build stage, a duplicate or a missing entry returns 400, and so does a non-empty list on a `ServiceBlueprint`. | [optional][default to []]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


