# AdvancedSettingRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | Option<**String**> | The key of the setting that must hold `value`, in the advanced settings that `scope` names. | [optional]
**value** | Option<**serde_json::Value**> | The value `key` must hold. It can be a boolean, a number, a text, a list, an object or null. | [optional]
**scope** | Option<**String**> | Where `key` lives: `CLUSTER`, the advanced settings of the cluster (the service's cluster for a service setting), or `SERVICE`, those of the same service; more values can appear. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


