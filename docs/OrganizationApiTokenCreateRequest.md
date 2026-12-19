# OrganizationApiTokenCreateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | Option<**String**> |  | [optional]
**scope** | Option<[**models::OrganizationApiTokenScope**](OrganizationApiTokenScope.md)> |  | [optional]
**role_id** | Option<**uuid::Uuid**> | the roleId provided by the \"List organization custom roles\" endpoint. | 
**allowed_cidrs** | Option<**Vec<String>**> | The client IP ranges the token works from, one IPv4 or IPv6 address or CIDR per entry. A request with the token from any other address is refused with 403 and the error code `IP_NOT_ALLOWED`. Empty or absent: the token works from any address. Qovery's API is reached over IPv4 only today, so an IPv6 range matches no request yet.  Set at creation only: no route changes them. To change them, create a new token and delete the old one.  The server keeps each entry as sent, with two exceptions: a bare address becomes a /32 or /128, and an IPv6 range is written in its canonical form (RFC 5952). It never masks a range: one with host bits set, such as `203.0.113.7/24`, is refused, and so is an entry that repeats an earlier one. It also refuses a `/0`; private, loopback, link-local, shared (CGNAT), unique local (ULA) and multicast ranges; and any range that holds one of Qovery's own egress addresses (`GET /api/ips`). A refused entry makes the request fail with 400, which lists every refused entry, and nothing is created.  When the request itself is made with a token that has ranges, every range must sit inside that token's ranges, and the new token gets that token's ranges when the request gives none.  Once organizations can set an IP allowlist of their own, a request with the token must come from an address both allow. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


