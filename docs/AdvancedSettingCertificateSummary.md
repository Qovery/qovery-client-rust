# AdvancedSettingCertificateSummary

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**set** | Option<**bool**> | Whether the cluster has a custom certificate. | [optional]
**readable** | Option<**bool**> | False when no certificate is set or its chain can't be read: `names` is then empty and `expires_at` null. | [optional]
**names** | Option<**Vec<String>**> | The leaf's DNS names, or its common name when it has none. At most 20 names of at most 253 characters each. | [optional]
**expires_at** | Option<**String**> | When the leaf expires. Null when `readable` is false. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


