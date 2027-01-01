# OrganizationEventReadVariable

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**uuid::Uuid**> | The variable's id. Null for a blueprint input, which has no id. | [optional]
**key** | Option<**String**> | The variable's key. | [optional]
**is_secret** | Option<**bool**> | True when the variable is a secret. | [optional]
**scope** | Option<[**models::ApiVariableScopeEnum**](APIVariableScopeEnum.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


