# EnvoyCustomCertificate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tls_crt** | **String** | The certificate chain, PEM encoded. | 
**tls_key** | **String** | The certificate's private key, PEM encoded. A secret: never log it or show it. A 409 of the advanced settings PATCH shows it as its `sha256:` fingerprint. In the PATCH's `expected`, it can be the private key or that fingerprint; in its `changes`, only the private key: a fingerprint is refused.  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


