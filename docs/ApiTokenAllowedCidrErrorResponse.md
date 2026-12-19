# ApiTokenAllowedCidrErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**index** | **i32** | Position of the entry in the request's `allowed_cidrs`, from 0. | 
**value** | **String** | The entry as sent. | 
**reason** | **String** | Why the entry is refused: - `INVALID_FORMAT`: not an IPv4 or IPv6 address or CIDR, a range with host bits set (such as `203.0.113.7/24`), or an entry that repeats an earlier one. - `ALL_ADDRESSES`: a `/0`, which would leave the token unrestricted. - `NON_PUBLIC_RANGE`: a private, loopback, link-local, shared (CGNAT), unique local (ULA) or multicast range. - `QOVERY_EGRESS_RANGE`: the range holds one of Qovery's own egress addresses (`GET /api/ips`). - `OUTSIDE_CREATOR_RANGES`: the request is made with a token that has ranges, and the entry is not inside them.  New reasons can appear: do not reject an unknown value. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


