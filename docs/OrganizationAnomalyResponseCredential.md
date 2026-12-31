# OrganizationAnomalyResponseCredential

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::OrganizationAnomalyCredentialKind**](OrganizationAnomalyCredentialKind.md) |  | 
**id** | **uuid::Uuid** | Id of the token. The `credentialId` filter of `listOrganizationAnomalies` matches it. | 
**name** | **String** | The token's name when the anomaly was recorded. It is kept after the token is deleted. | 
**revocable** | **bool** | `true` only when the token still exists and the organization can revoke it with `deleteOrganizationApiToken` or `deleteOrganizationPolicyApiToken`. `false` once the token is deleted. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


