# \OrganizationAnomalyApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_organization_anomaly**](OrganizationAnomalyApi.md#get_organization_anomaly) | **GET** /organization/{organizationId}/anomaly/{anomalyId} | Get an organization anomaly
[**list_organization_anomalies**](OrganizationAnomalyApi.md#list_organization_anomalies) | **GET** /organization/{organizationId}/anomaly | List organization anomalies



## get_organization_anomaly

> models::OrganizationAnomalyResponse get_organization_anomaly(organization_id, anomaly_id)
Get an organization anomaly

Get one anomaly of the organization. Requires the MANAGE_OTHER_ORGANIZATION_SETUP permission, as `listOrganizationAnomalies` does. Returns 404 when the organization has no anomaly with this id, or when the anomaly is not published for the organization. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**anomaly_id** | **uuid::Uuid** | Id of the anomaly. | [required] |

### Return type

[**models::OrganizationAnomalyResponse**](OrganizationAnomalyResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_organization_anomalies

> models::OrganizationAnomalyPaginatedResponseList list_organization_anomalies(organization_id, kind, target_id, credential_id, from_timestamp, to_timestamp, page, page_size)
List organization anomalies

List the anomalies of the organization, newest first. An anomaly is a pattern in the organization's audit activity that Qovery recorded, with a sentence that says what was observed and the `getOrganizationEvents` query that shows the activity behind it. Requires the MANAGE_OTHER_ORGANIZATION_SETUP permission, which also manages API tokens (organization owner, admin, DevOps, or a custom role that has it). Any other caller gets 403. An anomaly is listed only once it is published for the organization; until then it is not in the list. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**kind** | Option<[**OrganizationAnomalyKind**](OrganizationAnomalyKind.md)> | Only list the anomalies of this kind. An unknown kind returns 400. |  |
**target_id** | Option<**uuid::Uuid**> | Only list the anomalies that name this resource in their `targets`. |  |
**credential_id** | Option<**uuid::Uuid**> | Only list the anomalies about this API or policy token, the `credential.id` of the anomaly. |  |
**from_timestamp** | Option<**String**> | Only list the anomalies whose `created_at` is at or after this time. |  |
**to_timestamp** | Option<**String**> | Only list the anomalies whose `created_at` is before this time. |  |
**page** | Option<**i32**> | The page to return, starting at 1. A page after the last one has no results. |  |[default to 1]
**page_size** | Option<**i32**> | The number of anomalies per page. |  |[default to 20]

### Return type

[**models::OrganizationAnomalyPaginatedResponseList**](OrganizationAnomalyPaginatedResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

