# \TerraformConfigurationApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**edit_terraform_advanced_settings**](TerraformConfigurationApi.md#edit_terraform_advanced_settings) | **PUT** /terraform/{terraformId}/advancedSettings | Edit Advanced settings
[**get_terraform_advanced_settings**](TerraformConfigurationApi.md#get_terraform_advanced_settings) | **GET** /terraform/{terraformId}/advancedSettings | Get Advanced settings
[**get_terraform_advanced_settings_context**](TerraformConfigurationApi.md#get_terraform_advanced_settings_context) | **GET** /v1/organization/{organizationId}/terraform/{terraformId}/advancedSettings/context | Get advanced settings context



## edit_terraform_advanced_settings

> models::TerraformAdvancedSettings edit_terraform_advanced_settings(terraform_id, terraform_advanced_settings)
Edit Advanced settings

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**terraform_id** | **uuid::Uuid** |  | [required] |
**terraform_advanced_settings** | Option<[**TerraformAdvancedSettings**](TerraformAdvancedSettings.md)> |  |  |

### Return type

[**models::TerraformAdvancedSettings**](TerraformAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_terraform_advanced_settings

> models::TerraformAdvancedSettings get_terraform_advanced_settings(terraform_id)
Get Advanced settings

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**terraform_id** | **uuid::Uuid** |  | [required] |

### Return type

[**models::TerraformAdvancedSettings**](TerraformAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_terraform_advanced_settings_context

> models::AdvancedSettingsContextResponse get_terraform_advanced_settings_context(organization_id, terraform_id)
Get advanced settings context

What the Terraform service's advanced settings page needs beside the values `getTerraformAdvancedSettings` returns: which keys the caller may change and when each key last changed. A Terraform service takes no traffic through the gateway, so it inherits no setting from its cluster. Only the keys with something to say are listed. Requires VIEWER role on the Terraform service's project and on its cluster. `organizationId` must be the Terraform service's organization: another one answers 403. The answer depends on the caller's roles and is never cached.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**terraform_id** | **uuid::Uuid** | Terraform ID | [required] |

### Return type

[**models::AdvancedSettingsContextResponse**](AdvancedSettingsContextResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

