# AccessHistoryCredential

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::AccessHistoryCredentialKind**](AccessHistoryCredentialKind.md) |  | 
**id** | **String** | The member's id, as \"List organization members\" returns it, or the token's id. Empty for Qovery staff, and for a token Qovery could not identify. | 
**name** | Option<**String**> | The member's or the token's name when the requests were recorded, as the organization's audit log shows it. A later rename doesn't change it. Null for Qovery staff, or when no name was recorded. | [optional]
**deleted** | Option<**bool**> | True when the token has been deleted since, false when it still exists. Null for members and Qovery staff, and for a token with an empty `id`. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


