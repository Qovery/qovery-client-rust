# OrganizationPolicyApiToken

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**name** | Option<**String**> |  | [optional]
**description** | Option<**String**> |  | [optional]
**role_name** | Option<**String**> |  | [optional]
**role_id** | Option<**uuid::Uuid**> | The organization role this token acts as once its policy has allowed a request. Effective access is the intersection of this role and `opa_policy`. Fixed at creation. | [optional]
**opa_policy** | Option<**String**> | the Open Policy Agent (rego) policy evaluated on every request made with this token | [optional]
**creator_name** | Option<**String**> |  | [optional]
**expires_at** | Option<**String**> |  | [optional]
**last_used_at** | Option<**String**> | Time when token usage was last recorded. Updated periodically, so recent usage may not appear immediately. Null when no usage has been recorded. | [optional]
**allowed_cidrs** | Option<**Vec<String>**> | The client IP ranges the token works from, as sent at creation except that a bare address is returned as a /32 or /128 and an IPv6 range in its canonical form (RFC 5952). Fixed at creation. Empty when the token works from any address; treat an absent field the same way. | [optional][readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


