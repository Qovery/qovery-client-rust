# \EnvironmentNetworkApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**edit_environment_allowed_traffic_sources**](EnvironmentNetworkApi.md#edit_environment_allowed_traffic_sources) | **PUT** /environment/{environmentId}/allowedTrafficSources | Edit the environment's allowed traffic sources
[**get_environment_allowed_traffic_sources**](EnvironmentNetworkApi.md#get_environment_allowed_traffic_sources) | **GET** /environment/{environmentId}/allowedTrafficSources | Get the environment's allowed traffic sources
[**list_environment_allowed_traffic_source_candidates**](EnvironmentNetworkApi.md#list_environment_allowed_traffic_source_candidates) | **GET** /environment/{environmentId}/allowedTrafficSourceCandidates | List the environment's allowed traffic source candidates



## edit_environment_allowed_traffic_sources

> models::EnvironmentAllowedTrafficSourcesResponse edit_environment_allowed_traffic_sources(environment_id, environment_allowed_traffic_sources_request)
Edit the environment's allowed traffic sources

Replaces the whole list; an empty `sources` clears it. Saving never deploys anything: the change applies at the environment's next deploy or restart, and until then each entry's `state` and the response's `isolation` show what waits for it. On some clusters (EKS), connections already open when an entry is removed stay up until they close. * Needs MANAGER on the environment, for its environment type. Only the `(kind, id)` pairs the request adds, those not on the list now, are checked for VIEWER on their source, and only they can answer 400 `SOURCE_NOT_FOUND`. A kept entry is not checked: one the caller can't view, read with `visible` false, can be sent back as is and stays. * Adding an entry answers 400 `NOT_AVAILABLE_YET` while the environment's cluster runs an engine that doesn't apply allowed traffic sources yet. Keeping or removing entries is always accepted. * An environment source must be on the same cluster as this environment. Only an entry the request adds is checked: an entry kept from before, for example one a clone copied from another cluster, stays and shows as `NOT_APPLIED` with reason `NOT_ON_CLUSTER`. * A project source means the project's environments on this environment's cluster, preview environments excluded, as they stand when this environment deploys or restarts. An environment created in, cloned into or moved into that project later gets in after this environment's next deploy or restart. This environment's own project is accepted: it means every other environment of the project on the cluster. * Duplicates are removed. At most 50 entries. * Every change is recorded in the audit log, with the list before and after. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |
**environment_allowed_traffic_sources_request** | [**EnvironmentAllowedTrafficSourcesRequest**](EnvironmentAllowedTrafficSourcesRequest.md) |  | [required] |

### Return type

[**models::EnvironmentAllowedTrafficSourcesResponse**](EnvironmentAllowedTrafficSourcesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_environment_allowed_traffic_sources

> models::EnvironmentAllowedTrafficSourcesResponse get_environment_allowed_traffic_sources(environment_id)
Get the environment's allowed traffic sources

The environments and projects whose services may open connections to this environment over the cluster network. The list is used only while the environment is isolated, and changes apply at its next deploy or restart. It adds sources; it never narrows what isolation already opens: the services' public TCP and UDP ports and the ports listed in `isolation_open_ports` stay reachable from every pod of the cluster whatever this list says, and HTTP traffic through Qovery's gateway and ingress follows the isolation rules, not this list. Needs VIEWER on the environment. A source's name and its project or cluster are returned only to a caller who can view that source. A clone of this environment copies the list as it is: an entry that names this environment or its project keeps naming them. * An environment with apps discovered by ArgoCD can be a source, but only the services Qovery deploys in its namespace are covered. Apps that ArgoCD deploys run in ArgoCD's own namespaces: add those to the cluster's `network.isolation.allowed_namespaces`. Isolation can't be turned on for such an environment; when one is isolated already, on a cluster that supports isolation, its status says `NOT_APPLIED` with reason `ARGOCD_DISCOVERED`, and each entry of its own list says `NOT_APPLIED`. * On a cluster kind that doesn't support isolation the list is stored and has no effect: the status says `CLUSTER_NOT_SUPPORTED`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |

### Return type

[**models::EnvironmentAllowedTrafficSourcesResponse**](EnvironmentAllowedTrafficSourcesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_environment_allowed_traffic_source_candidates

> models::EnvironmentAllowedTrafficSourceCandidatesResponse list_environment_allowed_traffic_source_candidates(environment_id)
List the environment's allowed traffic source candidates

What the source picker of this environment may offer: the environments on the same cluster, this environment excluded, and the projects of the organization, each limited to what the caller can view. Needs VIEWER on the environment. It does not say which candidates are already on the list: read the list for that.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |

### Return type

[**models::EnvironmentAllowedTrafficSourceCandidatesResponse**](EnvironmentAllowedTrafficSourceCandidatesResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

