# WebhookAlertReceiverEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | **String** |  | 
**r#type** | [**models::AlertReceiverType**](AlertReceiverType.md) |  | 
**send_resolved** | **bool** |  | 
**owner** | Option<**String**> |  | [optional]
**severity** | Option<**String**> |  | [optional]
**webhook_url** | Option<**String**> | New HTTPS URL on a public host. Null or absent keeps the stored URL. Stored as a secret and never returned by the API. Refused with a 400: an IP address as host, a host without a dot, a `localhost`, `*.localhost`, `*.local`, `*.internal`, `*.cluster.local` or `*.svc` host, userinfo, a fragment, a port other than 443 or 1024 to 65535, and more than 2048 characters or any character that isn't printable ASCII. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


