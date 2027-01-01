# \OrganizationAccessHistoryApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_organization_access_history**](OrganizationAccessHistoryApi.md#list_organization_access_history) | **GET** /organization/{organizationId}/accessHistory | List the organization's access history
[**list_organization_access_history_credentials**](OrganizationAccessHistoryApi.md#list_organization_access_history_credentials) | **GET** /organization/{organizationId}/accessHistory/credentials | List the members and tokens of the organization's access history
[**list_organization_access_history_ip_addresses**](OrganizationAccessHistoryApi.md#list_organization_access_history_ip_addresses) | **GET** /organization/{organizationId}/accessHistory/ipAddresses | List the IP addresses of the organization's access history



## list_organization_access_history

> models::OrganizationAccessHistoryResponseList list_organization_access_history(organization_id, from, to, credential_kind, credential_id, ip_address, ip_status, client_family, page_size, continue_token)
List the organization's access history

Who reached the organization, from which IP address and with which client, hour by hour, over the last 30 days. Each result counts the requests of one member or token, from one IP address and one client family, in one clock hour (UTC).  * Only requests the API authorized on this organization are counted. Refused requests are   not: one refused for its IP address shows in the organization's events as   `IP_ALLOWLIST_REFUSED`. Calls of Qovery's own services, such as its deployment engine and   cluster agents, are not counted either. * The history is best-effort and `request_count` is approximate: a retried write can count   some requests twice, and a server that stops abruptly loses up to its last 30 seconds.   During an incident, such as the audit database being unavailable or a server overloaded,   whole periods can be missing: an hour with no row doesn't prove that nothing reached the   organization. * Requests Qovery relays from inside its own infrastructure have no IP address: the Console's   live logs, shell and port-forward (`QOVERY_LIVE`) and the hosted MCP server (`QOVERY_MCP`)   read `ip_status` `UNRESOLVED`. * Qovery staff access shows as `QOVERY_STAFF`, with no name, IP address or client. * Past a limit of distinct IP addresses and clients in an hour, for one member or token or   for the whole organization, the further requests are counted in an overflow row   (`overflow` true), and `limit_reached` is true. * The history keeps 30 days (`retention_days`). Older hours are deleted.  A row is in the period when its hour overlaps it: the hour starts before `to` and ends after `from`. Every filter is optional and they combine. Results are sorted by hour, most recent first; within an hour the order is stable from page to page, but it is not the order of `last_seen_at`. Requires the permission to manage the organization's members and roles (organization owner or admin), as listing its members does; anyone else gets 403. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**from** | Option<**String**> | Start of the period, inclusive. Defaults to 30 days before `to`. Clamped, as `to` is, to the retention, from 30 days before now to now, and not refused: the response's `from` is the value used. |  |
**to** | Option<**String**> | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then `from` and `to` are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for `to` not after `from` as sent, when both are sent. The response's `to` is the value used. |  |
**credential_kind** | Option<[**AccessHistoryCredentialKind**](AccessHistoryCredentialKind.md)> | Only list the requests of this kind of credential. Alone, it lists every member, or every token of that kind. The organization's overflow rows have no credential, so this filter leaves them out. |  |
**credential_id** | Option<**String**> | Only list the requests of this member or token, by the `id` of its `credential`. Requires `credentialKind`, otherwise the request is refused with 400. An empty value selects the empty `id`: with `API_TOKEN` or `POLICY_TOKEN`, the tokens of that kind Qovery could not identify. |  |
**ip_address** | Option<**String**> | Only list the requests from this IPv4 or IPv6 address. Qovery stores and returns addresses in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed) and normalizes this filter the same way, so any valid writing of an address matches. An IPv4-mapped IPv6 address is stored, returned and matched as its IPv4 address. A value that is not an IP address is refused with 400. Rows with no IP address never match. |  |
**ip_status** | Option<[**AccessHistoryIpStatus**](AccessHistoryIpStatus.md)> | Only list the rows with this `ip_status`. `UNRESOLVED` lists the requests whose IP address Qovery could not see. |  |
**client_family** | Option<[**AccessHistoryClientFamily**](AccessHistoryClientFamily.md)> | Only list the requests from this client family. |  |
**page_size** | Option<**i32**> | The number of results per page. |  |[default to 30]
**continue_token** | Option<**String**> | Opaque token for another page: the `next_page_token` or `previous_page_token` of a page. Send the same filters with it. It keeps the first page's period, whatever `from` and `to` say. It pins the results to the first page's snapshot: rows first written after the first page was read stay off the later pages, so no row moves from one page to another. The counts of the rows already there can still grow. |  |

### Return type

[**models::OrganizationAccessHistoryResponseList**](OrganizationAccessHistoryResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_organization_access_history_credentials

> models::OrganizationAccessHistoryCredentialResponseList list_organization_access_history_credentials(organization_id, from, to, page_size, continue_token)
List the members and tokens of the organization's access history

The members and tokens that reached the organization in the period, each once, to choose the `credentialKind` and `credentialId` filters of the other access history operations. Members who left the organization and deleted tokens are included, with the name of their most recent row; `deleted` says which tokens no longer exist. Qovery staff show once, as `QOVERY_STAFF`. The organization's overflow rows have no credential and are left out.  Same period and retention as `listOrganizationAccessHistory`. Results are sorted by the latest hour each one was seen in, most recent first, then by kind and id. Requires the permission to manage the organization's members and roles (organization owner or admin), as listing its members does; anyone else gets 403. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**from** | Option<**String**> | Start of the period, inclusive. Defaults to 30 days before `to`. Clamped, as `to` is, to the retention, from 30 days before now to now, and not refused: the response's `from` is the value used. |  |
**to** | Option<**String**> | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then `from` and `to` are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for `to` not after `from` as sent, when both are sent. The response's `to` is the value used. |  |
**page_size** | Option<**i32**> | The number of results per page. |  |[default to 30]
**continue_token** | Option<**String**> | Opaque token for another page: the `next_page_token` or `previous_page_token` of a page. It keeps the first page's period, whatever `from` and `to` say. It pins the results to the first page's snapshot: hourly rows first written after the first page was read don't count on the later pages. |  |

### Return type

[**models::OrganizationAccessHistoryCredentialResponseList**](OrganizationAccessHistoryCredentialResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_organization_access_history_ip_addresses

> models::OrganizationAccessHistoryIpAddressResponseList list_organization_access_history_ip_addresses(organization_id, from, to, credential_kind, credential_id, ip_address, ip_status, client_family, page_size, continue_token)
List the IP addresses of the organization's access history

Every IP address that reached the organization in the period, one result per address: how many requests came from it, when, which members and tokens used it and with which clients. It groups the rows of `listOrganizationAccessHistory`, with the same filters, period, limits and retention: see that operation for what is counted. Filters apply before grouping: with `credentialId`, each address counts only that member's or token's requests.  Requests with no known IP address are grouped by `ip_status`, one result each, with `ip_address` null: `UNRESOLVED` (requests Qovery relays from inside its own infrastructure, such as the Console's live logs, shell and port-forward and the hosted MCP server), `WITHHELD` (Qovery staff) and `OVER_CAP` (overflow rows). `request_count` is approximate, and during an incident an address can be missing from the list even though it reached the organization.  Results are sorted by the latest hour each address was seen in, most recent first, then by `ip_status` and address. Requires the permission to manage the organization's members and roles (organization owner or admin), as listing its members does; anyone else gets 403. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**from** | Option<**String**> | Start of the period, inclusive. Defaults to 30 days before `to`. Clamped, as `to` is, to the retention, from 30 days before now to now, and not refused: the response's `from` is the value used. |  |
**to** | Option<**String**> | End of the period, exclusive. Defaults to now. The period is worked out in this order: the defaults first, then `from` and `to` are each clamped to the retention, from 30 days before now to now. A period that clamping leaves empty, such as one that ends before the retention starts, returns an empty list with 200, not a 400. The only 400 is for `to` not after `from` as sent, when both are sent. The response's `to` is the value used. |  |
**credential_kind** | Option<[**AccessHistoryCredentialKind**](AccessHistoryCredentialKind.md)> | Only count the requests of this kind of credential. Alone, it counts every member, or every token of that kind. The organization's overflow rows have no credential, so this filter leaves them out. |  |
**credential_id** | Option<**String**> | Only count the requests of this member or token, by the `id` of its `credential`. Requires `credentialKind`, otherwise the request is refused with 400. An empty value selects the empty `id`: with `API_TOKEN` or `POLICY_TOKEN`, the tokens of that kind Qovery could not identify. |  |
**ip_address** | Option<**String**> | Only return this IPv4 or IPv6 address. Qovery stores and returns addresses in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed) and normalizes this filter the same way, so any valid writing of an address matches. An IPv4-mapped IPv6 address is stored, returned and matched as its IPv4 address. A value that is not an IP address is refused with 400. Requests with no IP address never match. |  |
**ip_status** | Option<[**AccessHistoryIpStatus**](AccessHistoryIpStatus.md)> | Only return the results with this `ip_status`. `UNRESOLVED` returns the one result for the requests whose IP address Qovery could not see. |  |
**client_family** | Option<[**AccessHistoryClientFamily**](AccessHistoryClientFamily.md)> | Only count the requests from this client family. |  |
**page_size** | Option<**i32**> | The number of results per page. |  |[default to 30]
**continue_token** | Option<**String**> | Opaque token for another page: the `next_page_token` or `previous_page_token` of a page. Send the same filters with it. It keeps the first page's period, whatever `from` and `to` say. It pins the results to the first page's snapshot: hourly rows first written after the first page was read don't count on the later pages. |  |

### Return type

[**models::OrganizationAccessHistoryIpAddressResponseList**](OrganizationAccessHistoryIpAddressResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

