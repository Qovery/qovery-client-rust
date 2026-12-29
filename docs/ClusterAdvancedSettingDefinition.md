# ClusterAdvancedSettingDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | The setting's key, as in the cluster's advanced settings (`getClusterAdvancedSettings`), for example `envoy.gateway_api.http_request_timeout_seconds`. | 
**label** | Option<**String**> | Short name to show, for example \"Request timeout\". | [optional]
**summary** | Option<**String**> | One or two sentences on what the setting does. Can be empty. | [optional]
**details** | Option<**String**> | The longer explanation, in plain text, with a blank line between paragraphs. Can be empty. | [optional]
**use_case** | Option<**String**> | When to change the setting. Can be empty. | [optional]
**category** | Option<**String**> | The `id` of its category in `categories`. Today `traffic`, `security_and_access`, `logs_and_audit`, `compute_and_cost` or `nginx_legacy`; more values can appear. | [optional]
**topic** | Option<**String**> | The `id` of its topic, one of the `topics` of its category, for example `timeouts_and_retries`; more values can appear. | [optional]
**position** | Option<**i32**> | Its place in the order to show the settings, from 1. | [optional]
**kind** | Option<**String**> | The field to draw, which can differ from how the value is stored (`stored_as`). Today `TOGGLE`, `CHOICE`, `MULTI_CHOICE`, `NUMBER`, `DURATION`, `PERCENT` (a fraction from 0 to 1: 0.8 is 80 %), `TEXT`, `LONG_TEXT`, `IP_LIST`, `TEXT_LIST`, `STATUS_CODES`, `KEY_VALUE`, `COMMAND`, `CERTIFICATE` or `CERTIFICATE_LIST`; more values can appear. A client that doesn't know a kind can draw the field from `stored_as`. | [optional]
**stored_as** | Option<**String**> | The value's shape on the wire, as the advanced settings routes, the CLI and Terraform send it. Today `BOOLEAN`, `BOOLEAN_TEXT` (a text holding one of the two `boolean_texts`), `NUMBER`, `TEXT`, `TEXT_LIST`, `NUMBER_LIST`, `COMMA_TEXT` (one text of comma-separated values), `MAP` (an object of texts), `OBJECT` or `OBJECT_LIST`; more values can appear. | [optional]
**boolean_texts** | Option<[**models::AdvancedSettingBooleanTexts**](AdvancedSettingBooleanTexts.md)> | The two texts a `BOOLEAN_TEXT` setting holds. Null for any other `stored_as`. | [optional]
**unit** | Option<**String**> | The unit of a number. Today `seconds`, `days`, `weeks`, `mCPU`, `MiB`, `GiB` or `percent` (a whole number: 80 is 80 %); more values can appear. Null when the value has no unit. | [optional]
**min** | Option<**f64**> | The smallest value the API accepts; on a list, for each entry. Null when the API checks no minimum. It holds on every cluster kind the setting applies to, and one of them may check a stricter one. | [optional]
**max** | Option<**f64**> | The largest value the API accepts; on a list, for each entry. Null when the API checks no maximum. It holds on every cluster kind the setting applies to, and one of them may check a stricter one. | [optional]
**max_items** | Option<**i32**> | The most entries a list setting accepts. Null when the API checks no limit. | [optional]
**pattern** | Option<**String**> | The Java regular expression the API matches a non-empty value against; on a list, each entry. Null when the API checks none. | [optional]
**default** | Option<**serde_json::Value**> | The default value: a boolean, a number, a text, a list, an object or null. Null when the setting is unset by default (`can_be_unset` true), or when Qovery sets the value per cluster (`can_be_unset` false, see `when_unset`). | [optional]
**can_be_unset** | Option<**bool**> | Whether the setting accepts null, which leaves it unset (see `when_unset`). | [optional]
**when_unset** | Option<**String**> | What happens while the setting is null, or what Qovery picks when it sets the value per cluster. Can be empty. | [optional]
**when_empty** | Option<**String**> | What an empty text or an empty list means. Can be empty. | [optional]
**when_zero** | Option<**String**> | What 0 means. Empty on every cluster setting today. | [optional]
**special_values** | Option<[**Vec<models::AdvancedSettingSpecialValue>**](AdvancedSettingSpecialValue.md)> | Values with a meaning of their own, such as -1 for \"No limit\". Empty on every cluster setting today. | [optional]
**choices** | Option<[**Vec<models::AdvancedSettingChoice>**](AdvancedSettingChoice.md)> | The values to offer, in the order to show them; on a list setting, each choice is one entry. Unless `accepts_other_values` is true, the API accepts no other value. Empty when the setting has no choices. | [optional]
**accepts_other_values** | Option<**bool**> | True when `choices` are only suggestions, and other values are accepted too. | [optional]
**common_values** | Option<[**Vec<models::AdvancedSettingCommonValue>**](AdvancedSettingCommonValue.md)> | Values people often pick, each with a short explanation, such as 60 for \"One minute\". | [optional]
**most_chosen** | Option<**serde_json::Value**> | The value most people pick, when it is known: a boolean, a number, a text, a list or an object. Null when it is not known. | [optional]
**popular_rank** | Option<**i32**> | From 1 to 10 for the settings people change most, 1 being the most. Null for the others. | [optional]
**search_words** | Option<**Vec<String>**> | Words and error codes people type to find the setting, such as `504` or `timeout`. | [optional]
**requires** | Option<[**Vec<models::AdvancedSettingRequirement>**](AdvancedSettingRequirement.md)> | What other settings must hold while this one holds a value (on, set, not empty). The API refuses a change that breaks it. | [optional]
**conflicts_with** | Option<**Vec<String>**> | Keys of the cluster settings that can't be used at the same time as this one. The API refuses a change that uses both. | [optional]
**cloud_providers** | Option<**Vec<String>**> | The cloud providers the setting works on. Today `AWS`, `SCW`, `GCP` or `AZURE`; more values can appear. Empty means every provider. | [optional]
**cluster_kinds** | Option<**Vec<String>**> | The kinds of cluster the setting works on. Today `EKS`, `DOKS`, `SCW_KAPSULE`, `GKE`, `AKS`, `EKS_SELF_MANAGED`, `SCW_SELF_MANAGED`, `GKE_SELF_MANAGED`, `AKS_SELF_MANAGED`, `EKS_ANYWHERE` or `SELF_MANAGED`; more values can appear. Empty means every kind. | [optional]
**impact** | Option<[**Vec<models::AdvancedSettingImpact>**](AdvancedSettingImpact.md)> | What changing the setting causes, each with the sentence to show. Empty when it causes nothing to warn about. | [optional]
**locked** | Option<[**models::AdvancedSettingLock**](AdvancedSettingLock.md)> | When the setting stops being editable, and why. Null when it can always be changed. | [optional]
**secret_fields** | Option<**Vec<String>**> | The fields of the value that hold a secret: a client masks them, and never shows or logs them. Today only `tls_key`, on `envoy.custom_certificate`. | [optional]
**docs_url** | Option<**String**> | A link to the setting's page on a Qovery documentation site. Null when there is none. | [optional]
**legacy** | Option<**bool**> | True for a setting of the NGINX ingress, which Envoy Gateway replaces. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


