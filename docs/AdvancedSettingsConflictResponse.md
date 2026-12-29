# AdvancedSettingsConflictResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | The setting key. | 
**current_value** | Option<**serde_json::Value**> | The value the key holds now. It can be a boolean, a number, a text, a list, an object or null. For `envoy.custom_certificate`, `tls_key` is its `sha256:` fingerprint: `expected` accepts it as it is. | [optional]
**changed_at** | Option<**String**> | When a save set the key to `current_value`, if a save of the last 3 days did. Null otherwise. | [optional]
**origin** | Option<**String**> | The client the change came from, as that client reported it, not a verified identity. Today `API`, `CLI`, `CONSOLE`, `GIT`, `QOVERY_INTERNAL`, `SKILL`, `TERRAFORM_PROVIDER` or `UNKNOWN`, which goes with a null `changed_at`; more values can appear. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


