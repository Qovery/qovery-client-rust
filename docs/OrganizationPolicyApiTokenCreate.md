# OrganizationPolicyApiTokenCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**name** | Option<**String**> |  | [optional]
**description** | Option<**String**> |  | [optional]
**role_name** | Option<**String**> |  | [optional]
**role_id** | Option<**uuid::Uuid**> | The organization role this token acts as once its policy has allowed a request. Effective access is the intersection of this role and its policy. Fixed at creation. | [optional]
**token** | Option<**String**> | the generated token to send in 'Authorization' header prefixed by 'Token '. It is returned only here and cannot be retrieved afterwards. | [optional]
**creator_name** | Option<**String**> |  | [optional]
**user_sub** | Option<**String**> |  | [optional]
**expires_at** | Option<**String**> |  | [optional]
**allowed_cidrs** | Option<**Vec<String>**> | The client IP ranges the token works from, as sent at creation except that a bare address is returned as a /32 or /128 and an IPv6 range in its canonical form (RFC 5952). Fixed at creation. Empty when the token works from any address; treat an absent field the same way. | [optional][readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


