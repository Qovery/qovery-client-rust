# \AdvancedSettingsApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_cluster_advanced_settings_definitions**](AdvancedSettingsApi.md#get_cluster_advanced_settings_definitions) | **GET** /v1/advancedSettings/cluster/definitions | List the definitions of the cluster advanced settings
[**get_service_advanced_settings_definitions**](AdvancedSettingsApi.md#get_service_advanced_settings_definitions) | **GET** /v1/advancedSettings/service/definitions | List the definitions of the service advanced settings



## get_cluster_advanced_settings_definitions

> models::ClusterAdvancedSettingsDefinitionsResponse get_cluster_advanced_settings_definitions(if_none_match)
List the definitions of the cluster advanced settings

Describe every cluster advanced setting, to show and explain it: its label and texts, its category and topic, the field to draw (`kind`) and the value's shape (`stored_as`), the limits and rules the API checks, its choices, its default and where it applies. It holds no value of any cluster: read those with `getClusterAdvancedSettings`. Any authenticated caller can call it, and every caller gets the same answer.  The answer changes only with a new version of the API. It carries an `ETag` and lets the caller keep it for 5 minutes (`Cache-Control`). After that, send the ETag back in `If-None-Match` to get a 304 with no body while the copy is still current. A 500 means this version of the API can't serve the definitions; the other advanced settings routes keep working.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**if_none_match** | Option<**String**> | The ETag of the caller's cached copy of the definitions. When it matches the current ETag, the response is a 304 with no body. A weak tag (`W/` before the quotes), a comma-separated list holding the ETag, and `*` match too. |  |

### Return type

[**models::ClusterAdvancedSettingsDefinitionsResponse**](ClusterAdvancedSettingsDefinitionsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_service_advanced_settings_definitions

> models::ServiceAdvancedSettingsDefinitionsResponse get_service_advanced_settings_definitions(if_none_match)
List the definitions of the service advanced settings

Describe every advanced setting of applications, containers, Helm charts, jobs and Terraform services, to show and explain it: its label and texts, its category and topic, the field to draw (`kind`) and the value's shape (`stored_as`), the limits and rules the API checks, its choices, the service types that have it and their defaults, and the cluster setting it inherits from. It holds no value of any service: read those with each service's advanced settings route (`getAdvancedSettings` for an application, `getContainerAdvancedSettings`, `getHelmAdvancedSettings`, `getJobAdvancedSettings`, `getTerraformAdvancedSettings`). Any authenticated caller can call it, and every caller gets the same answer.  Read a service's default in `default_by_type`, under its type, never in `default` alone: `default` is null when the types' defaults differ.  The answer changes only with a new version of the API. It carries an `ETag` and lets the caller keep it for 5 minutes (`Cache-Control`). After that, send the ETag back in `If-None-Match` to get a 304 with no body while the copy is still current. A 500 means this version of the API can't serve the definitions; the other advanced settings routes keep working.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**if_none_match** | Option<**String**> | The ETag of the caller's cached copy of the definitions. When it matches the current ETag, the response is a 304 with no body. A weak tag (`W/` before the quotes), a comma-separated list holding the ETag, and `*` match too. |  |

### Return type

[**models::ServiceAdvancedSettingsDefinitionsResponse**](ServiceAdvancedSettingsDefinitionsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

