# ServiceAdvancedSettingsDefinitionsResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**categories** | Option<[**Vec<models::AdvancedSettingCategory>**](AdvancedSettingCategory.md)> | The categories that group the settings, in the order to show them, each with its topics. | [optional]
**common_needs** | Option<[**Vec<models::AdvancedSettingCommonNeed>**](AdvancedSettingCommonNeed.md)> | Ready searches to offer before people type, in the order to show them. | [optional]
**settings** | Option<[**Vec<models::ServiceAdvancedSettingDefinition>**](ServiceAdvancedSettingDefinition.md)> | One definition per service advanced setting, sorted by `position`. A key that several service types have is listed once. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


