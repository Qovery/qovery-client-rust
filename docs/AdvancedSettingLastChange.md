# AdvancedSettingLastChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**changed_at** | Option<**String**> | When the change was made. Null, with `origin` `UNKNOWN`, when the key changed but no recorded change explains its current value: something that records no change set it since, such as a migration. It doesn't mean the key never changed. | [optional]
**origin** | Option<**String**> | The client the change came from, as that client reported it: not a verified identity, nor an audit record. Today `API`, `CLI`, `CONSOLE`, `GIT`, `QOVERY_INTERNAL` (a Qovery team member made the change; no client can claim it), `SKILL`, `TERRAFORM_PROVIDER` or `UNKNOWN` (with a null `changed_at`); more values can appear. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


