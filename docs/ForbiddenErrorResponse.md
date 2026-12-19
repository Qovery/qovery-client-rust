# ForbiddenErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**error** | Option<**String**> | Machine-readable reason. `IP_NOT_ALLOWED`: the request is made with an API or policy token from an address outside the token's `allowed_cidrs`. New codes can appear: do not reject an unknown value. | [optional]
**message** | Option<**String**> | Plain text to show to the user. | [optional]
**client_ip** | Option<**String**> | The client address Qovery saw for this request. Null when Qovery could not tell it: a token with ranges is then refused. | [optional]
**request_id** | Option<**String**> | Id of the request, to give Qovery support. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


