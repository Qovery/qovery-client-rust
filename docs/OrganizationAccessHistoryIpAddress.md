# OrganizationAccessHistoryIpAddress

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ip_address** | Option<**String**> | The IPv4 or IPv6 address, in canonical form (IPv6 as in RFC 5952: lowercase, zeros compressed; an IPv4-mapped IPv6 address as its IPv4 address). Null unless `ip_status` is `RESOLVED`. | [optional]
**ip_status** | [**models::AccessHistoryIpStatus**](AccessHistoryIpStatus.md) |  | 
**request_count** | **i64** | How many requests the item counts over the period. Approximate, as the `request_count` of each hourly row. | 
**first_seen_at** | **String** | Time of the first request the item counts, in UTC. | 
**last_seen_at** | **String** | Time of the last request the item counts, in UTC. | 
**credential_count** | **i32** | How many distinct members and tokens made the item's requests, Qovery staff counting as one. 0 for an `OVER_CAP` item that holds only the organization's overflow rows, which have no credential. | 
**credentials** | [**Vec<models::AccessHistoryCredential>**](AccessHistoryCredential.md) | The members and tokens of the item seen most recently, at most 3, most recent first. `credential_count` says how many there are in all. Empty when `credential_count` is 0. | 
**client_families** | [**Vec<models::AccessHistoryClientFamily>**](AccessHistoryClientFamily.md) | Every client family of the item's requests, each once. Empty when none is recorded, as for Qovery staff and overflow rows. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


