# AdvancedSettingsContextResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**history** | Option<[**models::AdvancedSettingsHistory**](AdvancedSettingsHistory.md)> |  | [optional]
**settings** | Option<[**Vec<models::AdvancedSettingContext>**](AdvancedSettingContext.md)> | The keys with something to say, ordered by key. A key that isn't listed takes the definitions' default, can be changed, applies, and has no known last change. Each entry answers for its own key only: a save can still be refused because of another key's value. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


