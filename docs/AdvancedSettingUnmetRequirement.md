# AdvancedSettingUnmetRequirement

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | Option<**String**> | The setting that must be set first. Null when the requirement is not a setting, such as a container registry of the organization. | [optional]
**label** | Option<**String**> | The label of the setting `key` names, or what is needed when `key` is null, as a text to show. | [optional]
**needed_value** | Option<**serde_json::Value**> | The value `key` needs, as the settings hold it, or true when `key` is null. Can be a boolean, a number, a text, a list, an object or null. | [optional]
**scope** | Option<**String**> | Where the requirement lies. Today `CLUSTER`, `SERVICE` or `ORGANIZATION`; more values can appear. | [optional]
**cluster_name** | Option<**String**> | The name of the cluster whose setting must be set. Null when the requirement is not a cluster's. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


