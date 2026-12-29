# AdvancedSettingContext

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | The setting's key, as in the settings schema and the definitions. | 
**default** | Option<**serde_json::Value**> | A cluster's only: this cluster's default where the definitions give none or another one, or where `default_uncertain` is true. It is the value the cluster got at its creation. Can be a boolean, a number, a text, a list, an object or null: null where the definitions' `default` applies. | [optional]
**default_uncertain** | Option<**bool**> | A cluster's only, set with `default`: true when this default changed over time, so an older cluster may have got another value than `default`. Null when `default` is null. | [optional]
**inherited_value** | Option<**serde_json::Value**> | The cluster's value of the key, which the service gets at its next deploy while `follows_cluster` is true. Only on the gateway timeout and retry keys an application, a container or a Helm service can leave to its cluster (the definitions' `inherits_from`): never another value of the cluster. Can be a boolean, a number, a text, a list, an object or null: null when the cluster leaves the key to the gateway's own default, or when `inherited_unknown_reason` says why it can't be told. | [optional]
**inherited_from** | Option<**String**> | The name of the cluster `inherited_value` comes from. Null when the cluster can't be read. | [optional]
**inherited_unknown_reason** | Option<**String**> | Why the cluster's value can't be told, as a sentence to show: the cluster's value is managed outside Qovery, or the cluster can't be read right now. Null when the value is known. | [optional]
**follows_cluster** | Option<**bool**> | On the keys a service can leave to its cluster: true while the service leaves the key unset (null, 0 for an HTTP timeout, or a blank text for a list), so the cluster's value applies at the next deploy. Null on every other key. | [optional]
**editable** | Option<**bool**> | Whether the value can be changed. On a service, whether the caller may change it, as PATCH checks it: MANAGER role on the project, and for the nginx snippet keys ADMIN role on the project and on the cluster. On a cluster, false while a lock of the definitions holds (after the first deployment, for example) or while the key is managed outside Qovery on this cluster, with `locked_reason`. | [optional]
**locked_reason** | Option<**String**> | A cluster's only: why the key is locked, as a sentence to show. With `editable` true, the value can be replaced but not cleared. | [optional]
**supported** | Option<**bool**> | A cluster's only. False when the key doesn't apply to this cluster, as `unsupported_reason` says. | [optional]
**unsupported_reason** | Option<**String**> | A cluster's only: why the key doesn't apply to this cluster, as a sentence to show (\"Only on clusters with Karpenter.\"). | [optional]
**unsupported_choices** | Option<[**Vec<models::AdvancedSettingUnsupportedChoice>**](AdvancedSettingUnsupportedChoice.md)> | A cluster's only. The values of the key a save refuses on this cluster, each with the reason. | [optional]
**unmet_requirements** | Option<[**Vec<models::AdvancedSettingUnmetRequirement>**](AdvancedSettingUnmetRequirement.md)> | A cluster's only. Where the key applies, what must be set first for it to take effect. | [optional]
**last_change** | Option<[**models::AdvancedSettingLastChange**](AdvancedSettingLastChange.md)> | When the key's current value was set, and from which client. Null when the key didn't change within `history.window_days`, or when `history.available` is false. | [optional]
**certificate** | Option<[**models::AdvancedSettingCertificateSummary**](AdvancedSettingCertificateSummary.md)> | A cluster's only, on `envoy.custom_certificate`: a summary of the custom certificate. Null on every other key. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


