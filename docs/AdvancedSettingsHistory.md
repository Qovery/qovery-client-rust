# AdvancedSettingsHistory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | Option<**bool**> | False when the last changes couldn't be read: every `last_change` is then null, and clients show the last change as unknown. | [optional]
**window_days** | Option<**i32**> | How many days back the last changes were read: as far back as the organization keeps its events, at most 30. Null when `available` is false. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


