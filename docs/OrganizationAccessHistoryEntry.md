# OrganizationAccessHistoryEntry

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**credential** | Option<[**models::AccessHistoryCredential**](AccessHistoryCredential.md)> | Who made the requests. Null on the organization's overflow row. | [optional]
**ip_address** | Option<**String**> | The IPv4 or IPv6 address the requests came from, in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed; an IPv4-mapped IPv6 address as its IPv4 address). Null unless `ip_status` is `RESOLVED`. | [optional]
**ip_status** | [**models::AccessHistoryIpStatus**](AccessHistoryIpStatus.md) |  | 
**client_family** | Option<[**models::AccessHistoryClientFamily**](AccessHistoryClientFamily.md)> | The client that made the requests. Null for Qovery staff and on overflow rows. | [optional]
**hour_start** | **String** | Start of the clock hour the row counts, in UTC, on the hour. | 
**first_seen_at** | **String** | Time of the first request the row counts, in UTC, within its hour. | 
**last_seen_at** | **String** | Time of the last request the row counts, in UTC, within its hour. | 
**request_count** | **i64** | How many requests the row counts. Approximate: a retried write can count some requests twice, and a server that stops abruptly loses up to its last 30 seconds. During an incident whole periods can be missing, so the history can count fewer requests than were made. | 
**overflow** | **bool** | True on an overflow row, whose `ip_status` is `OVER_CAP`: it counts the requests past the hour's limit of distinct IP addresses and clients. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


