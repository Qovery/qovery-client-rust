# KedaScalerResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**scaler_type** | **String** |  | 
**enabled** | **bool** |  | 
**role** | [**models::KedaScalerRole**](KedaScalerRole.md) |  | 
**config_json** | Option<**serde_json::Value**> | Scaler `metadata` only, as an object of string values, e.g. `{\"query\": \"...\", \"threshold\": \"10\"}`. Other trigger fields (`name`, `metricType`, `useCachedMetrics`) are only available through `config_yaml`. | [optional]
**config_yaml** | Option<**String**> | Body of the KEDA trigger as YAML, without `type` (from `scaler_type`) and `authenticationRef` (from `trigger_authentication`). Scaler settings are under `metadata:`, next to the optional `name`, `metricType` and `useCachedMetrics`. | [optional]
**trigger_authentication** | Option<[**models::KedaTriggerAuthenticationResponse**](KedaTriggerAuthenticationResponse.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


