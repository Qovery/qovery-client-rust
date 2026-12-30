# \ContainerConfigurationApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**edit_container_advanced_settings**](ContainerConfigurationApi.md#edit_container_advanced_settings) | **PUT** /container/{containerId}/advancedSettings | Edit advanced settings
[**edit_container_network**](ContainerConfigurationApi.md#edit_container_network) | **PUT** /container/{containerId}/network | Edit Container Network
[**get_container_advanced_settings**](ContainerConfigurationApi.md#get_container_advanced_settings) | **GET** /container/{containerId}/advancedSettings | Get advanced settings
[**get_container_advanced_settings_context**](ContainerConfigurationApi.md#get_container_advanced_settings_context) | **GET** /v1/organization/{organizationId}/container/{containerId}/advancedSettings/context | Get advanced settings context
[**get_container_network**](ContainerConfigurationApi.md#get_container_network) | **GET** /container/{containerId}/network | Get Container Network information
[**patch_container_advanced_settings**](ContainerConfigurationApi.md#patch_container_advanced_settings) | **PATCH** /container/{containerId}/advancedSettings | Change some advanced settings



## edit_container_advanced_settings

> models::ContainerAdvancedSettings edit_container_advanced_settings(container_id, container_advanced_settings)
Edit advanced settings

Edit advanced settings by returning table of advanced settings.  A key of the body that names no container setting is ignored, and the 200 lists it in `warnings`. The `warnings` of an answer sent back as a body is ignored.  A 400 saves nothing. Its `detail` is the first problem the checks found, worded as before `errors` existed. The codes in its `errors`: * `INVALID_TYPE`: the value doesn't read as the key's type, such as a text for an object or a   negative number for a key of 0 or more, or is `null` for a key that can't be null. A number   or boolean key reads `null` as 0 or false, refused only when that changes the stored value. * `INVALID_VALUE`: a check of the settings refused the value.  A body that isn't a JSON object, or a refusal outside the settings checks, gets a 400 without `errors`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**container_id** | **uuid::Uuid** | Container ID | [required] |
**container_advanced_settings** | Option<[**ContainerAdvancedSettings**](ContainerAdvancedSettings.md)> |  |  |

### Return type

[**models::ContainerAdvancedSettings**](ContainerAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_container_network

> models::ContainerNetwork edit_container_network(container_id, container_network_request)
Edit Container Network

Edit the Network settings of the container.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**container_id** | **uuid::Uuid** | Container ID | [required] |
**container_network_request** | Option<[**ContainerNetworkRequest**](ContainerNetworkRequest.md)> |  |  |

### Return type

[**models::ContainerNetwork**](ContainerNetwork.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_container_advanced_settings

> models::ContainerAdvancedSettings get_container_advanced_settings(container_id)
Get advanced settings

Get list and values of the advanced settings of the container. Default values for each setting are available in [our documentation](https://hub.qovery.com/docs/using-qovery/configuration/advanced-settings/) 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**container_id** | **uuid::Uuid** | Container ID | [required] |

### Return type

[**models::ContainerAdvancedSettings**](ContainerAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_container_advanced_settings_context

> models::AdvancedSettingsContextResponse get_container_advanced_settings_context(organization_id, container_id)
Get advanced settings context

What the container's advanced settings page needs beside the values `getContainerAdvancedSettings` returns: which keys the caller may change, when each key last changed, and for the gateway timeouts and retries the container leaves to its cluster, the cluster's value, applied at the next deploy. Only the keys with something to say are listed. Requires VIEWER role on the container's project and on its cluster. `organizationId` must be the container's organization: another one answers 403. The answer depends on the caller's roles and is never cached.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**container_id** | **uuid::Uuid** | Container ID | [required] |

### Return type

[**models::AdvancedSettingsContextResponse**](AdvancedSettingsContextResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_container_network

> models::ContainerNetwork get_container_network(container_id)
Get Container Network information

Get status of the container network settings.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**container_id** | **uuid::Uuid** | Container ID | [required] |

### Return type

[**models::ContainerNetwork**](ContainerNetwork.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_container_advanced_settings

> models::ContainerAdvancedSettings patch_container_advanced_settings(container_id, advanced_settings_patch_request)
Change some advanced settings

Saves only the keys of `changes` and `reset`: every other setting keeps its stored value. A key of `reset` goes back to the value a new container on the same cluster gets. A body with no key in either saves nothing and returns the settings.  Put in `expected` the value you read for each key you change: when another save changed one since, nothing is saved and the API answers 409.  The settings are checked as they would be saved, with the rules of the PUT. The caller needs the manager permission on the project and the viewer permission on the cluster, as for the PUT. Changing or resetting `network.ingress.nginx_controller_server_snippet` or `network.ingress.nginx_controller_configuration_snippet` also needs the admin permission on the project and on the cluster.  The codes in the `errors` of a 400: * `INVALID_BODY`: the body isn't a JSON object of at most 1 MiB, without duplicate keys or   more than 10 levels of nesting, holding only `changes` (an object), `reset` (a list of   keys) and `expected` (an object); or a key is twice in `reset`. * `UNKNOWN_KEY`: `key`, as sent, is not a container setting. * `ALIAS_KEY`: the key sent is an old name of the setting `key`. * `CHANGED_AND_RESET`: the key is both in `changes` and in `reset`. * `EXPECTED_WITHOUT_CHANGE`: the key is in `expected` only. * `INVALID_TYPE`: the value doesn't have the key's type, or is `null` for a key that can't   be null. * `INVALID_VALUE`: a check of the settings refused the value.  A 500 means the stored settings can't be read: nothing was saved. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**container_id** | **uuid::Uuid** | Container ID | [required] |
**advanced_settings_patch_request** | [**AdvancedSettingsPatchRequest**](AdvancedSettingsPatchRequest.md) |  | [required] |

### Return type

[**models::ContainerAdvancedSettings**](ContainerAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

