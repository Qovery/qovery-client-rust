# \TerraformConfigurationApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**edit_terraform_advanced_settings**](TerraformConfigurationApi.md#edit_terraform_advanced_settings) | **PUT** /terraform/{terraformId}/advancedSettings | Edit Advanced settings
[**get_terraform_advanced_settings**](TerraformConfigurationApi.md#get_terraform_advanced_settings) | **GET** /terraform/{terraformId}/advancedSettings | Get Advanced settings
[**get_terraform_advanced_settings_context**](TerraformConfigurationApi.md#get_terraform_advanced_settings_context) | **GET** /v1/organization/{organizationId}/terraform/{terraformId}/advancedSettings/context | Get advanced settings context
[**patch_terraform_advanced_settings**](TerraformConfigurationApi.md#patch_terraform_advanced_settings) | **PATCH** /terraform/{terraformId}/advancedSettings | Change some advanced settings



## edit_terraform_advanced_settings

> models::TerraformAdvancedSettings edit_terraform_advanced_settings(terraform_id, terraform_advanced_settings)
Edit Advanced settings

A key of the body that names no Terraform service setting is ignored, and the 200 lists it in `warnings`. The `warnings` of an answer sent back as a body is ignored.  A 400 saves nothing. Its `detail` is the first problem the checks found, worded as before `errors` existed. The codes in its `errors`: * `INVALID_TYPE`: the value doesn't read as the key's type, such as a text for an object or a   negative number for a key of 0 or more, or is `null` for a key that can't be null. A number   or boolean key reads `null` as 0 or false, refused only when that changes the stored value. * `INVALID_VALUE`: a check of the settings, those of the `build.*` keys included, refused   the value. When saving the build settings fails after the checks, `key` is `\"\"`.  A body that isn't a JSON object, or a refusal outside the settings checks, gets a 400 without `errors`. 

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
- **Accept**: application/json, application/problem+json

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


## patch_terraform_advanced_settings

> models::TerraformAdvancedSettings patch_terraform_advanced_settings(terraform_id, advanced_settings_patch_request)
Change some advanced settings

Saves only the keys of `changes` and `reset`: every other setting keeps its stored value. A key of `reset` goes back to the value a new Terraform service on the same cluster gets. A body with no key in either saves nothing and returns the settings.  Put in `expected` the value you read for each key you change: when another save changed one since, nothing is saved and the API answers 409.  The settings are checked as they would be saved, with the rules of the PUT. The caller needs the manager permission on the project and the viewer permission on the cluster, as for the PUT.  The codes in the `errors` of a 400: * `INVALID_BODY`: the body isn't a JSON object of at most 1 MiB, without duplicate keys or   more than 10 levels of nesting, holding only `changes` (an object), `reset` (a list of   keys) and `expected` (an object); or a key is twice in `reset`. * `UNKNOWN_KEY`: `key`, as sent, is not a Terraform service setting. * `ALIAS_KEY`: the key sent is an old name of the setting `key`. * `CHANGED_AND_RESET`: the key is both in `changes` and in `reset`. * `EXPECTED_WITHOUT_CHANGE`: the key is in `expected` only. * `INVALID_TYPE`: the value doesn't have the key's type, or is `null` for a key that can't   be null. * `INVALID_VALUE`: a check of the settings, those of the `build.*` keys included, refused   the value.  A 500 means the stored settings can't be read: nothing was saved. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**terraform_id** | **uuid::Uuid** |  | [required] |
**advanced_settings_patch_request** | [**AdvancedSettingsPatchRequest**](AdvancedSettingsPatchRequest.md) |  | [required] |

### Return type

[**models::TerraformAdvancedSettings**](TerraformAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

