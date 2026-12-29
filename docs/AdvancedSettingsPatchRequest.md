# AdvancedSettingsPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**changes** | Option<**std::collections::HashMap<String, serde_json::Value>**> | The new value of each key. Each value can be a boolean, a number, a text, a list, an object or null, and must have the type the settings schema gives the key: `null` only for a key that can be null. A value replaces the stored one whole: send the whole list or object. For `envoy.custom_certificate`, `tls_key` takes the private key itself: its `sha256:` fingerprint, as a 409 shows it, is refused. | [optional]
**reset** | Option<**Vec<String>**> | The keys to set back to their default value, which the operation's description gives. A key can't be both here and in `changes`. | [optional]
**expected** | Option<**std::collections::HashMap<String, serde_json::Value>**> | The value the client read for keys of `changes` or `reset`. Each value can be a boolean, a number, a text, a list, an object or null. When a key's stored value is no longer this one, nothing is saved and the API answers 409. A key whose stored value already is the one the request sets is no conflict, so a request that succeeded can be sent again. For `envoy.custom_certificate`, `tls_key` can be the private key or its `sha256:` fingerprint. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


