# EnvoyClientValidationCaCertificate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Name of the certificate, used once in the list. A Kubernetes DNS-1123 label of at most 39 characters: lowercase letters, digits and `-`, starting and ending with a letter or a digit. Qovery prefixes it with `envoy-client-validation-` to name its Kubernetes Secret.  | 
**ca_crt** | **String** | The CA certificate, or a bundle of them, PEM encoded. Never a private key. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


