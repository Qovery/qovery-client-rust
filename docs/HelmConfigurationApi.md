# \HelmConfigurationApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**edit_helm_advanced_settings**](HelmConfigurationApi.md#edit_helm_advanced_settings) | **PUT** /helm/{helmId}/advancedSettings | Edit advanced settings
[**get_helm_advanced_settings**](HelmConfigurationApi.md#get_helm_advanced_settings) | **GET** /helm/{helmId}/advancedSettings | Get advanced settings
[**get_helm_advanced_settings_context**](HelmConfigurationApi.md#get_helm_advanced_settings_context) | **GET** /v1/organization/{organizationId}/helm/{helmId}/advancedSettings/context | Get advanced settings context



## edit_helm_advanced_settings

> models::HelmAdvancedSettings edit_helm_advanced_settings(helm_id, helm_advanced_settings)
Edit advanced settings

Edit advanced settings by returning table of advanced settings.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**helm_id** | **uuid::Uuid** | Helm ID | [required] |
**helm_advanced_settings** | Option<[**HelmAdvancedSettings**](HelmAdvancedSettings.md)> |  |  |

### Return type

[**models::HelmAdvancedSettings**](HelmAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_helm_advanced_settings

> models::HelmAdvancedSettings get_helm_advanced_settings(helm_id)
Get advanced settings

Get list and values of the advanced settings of the helm.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**helm_id** | **uuid::Uuid** | Helm ID | [required] |

### Return type

[**models::HelmAdvancedSettings**](HelmAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_helm_advanced_settings_context

> models::AdvancedSettingsContextResponse get_helm_advanced_settings_context(organization_id, helm_id)
Get advanced settings context

What the Helm service's advanced settings page needs beside the values `getHelmAdvancedSettings` returns: which keys the caller may change, when each key last changed, and for the gateway timeouts and retries the Helm service leaves to its cluster, the cluster's value, applied at the next deploy. Only the keys with something to say are listed. Requires VIEWER role on the Helm service's project and on its cluster. `organizationId` must be the Helm service's organization: another one answers 403. The answer depends on the caller's roles and is never cached.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**helm_id** | **uuid::Uuid** | Helm ID | [required] |

### Return type

[**models::AdvancedSettingsContextResponse**](AdvancedSettingsContextResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

