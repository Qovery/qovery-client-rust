# AdvancedSettingsErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | The setting key the error is about. `\"\"` when the error concerns no single key, such as a body that isn't JSON. | 
**related_keys** | Option<**Vec<String>**> | The other settings the problem ties `key` to, such as the minimum a maximum must not go below. Empty when there are none. | [optional]
**code** | Option<**String**> | Why the key is refused. Today `INVALID_BODY`, `UNKNOWN_KEY`, `ALIAS_KEY`, `CHANGED_AND_RESET`, `EXPECTED_WITHOUT_CHANGE`, `INVALID_TYPE`, `RESET_NOT_ALLOWED`, `NOT_EDITABLE` or `INVALID_VALUE`; more values can appear. The operation's description says which codes it sends and what they mean. | [optional]
**message** | Option<**String**> | What to fix, in English, to show to the user who sent the request. It can quote the refused value. | [optional]
**source** | Option<**String**> | `request` when the request brings the error. `stored` when the stored settings already fail the same check, so leaving the key out of the request doesn't fix it. More values can appear. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


