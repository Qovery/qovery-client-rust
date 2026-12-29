# ClusterAdvancedSettingsDefinitionsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**categories** | Option<[**Vec<models::AdvancedSettingCategory>**](AdvancedSettingCategory.md)> | The categories that group the settings, in the order to show them, each with its topics. | [optional]
**common_needs** | Option<[**Vec<models::AdvancedSettingCommonNeed>**](AdvancedSettingCommonNeed.md)> | Ready searches to offer before people type, in the order to show them. | [optional]
**settings** | Option<[**Vec<models::ClusterAdvancedSettingDefinition>**](ClusterAdvancedSettingDefinition.md)> | One definition per cluster advanced setting, sorted by `position`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


