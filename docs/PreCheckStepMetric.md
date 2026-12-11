# PreCheckStepMetric

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | CLOUD_CREDENTIALS_CHECK (once per deployment), GIT_CHECK (once per service built or fetched from Git) or IMAGE_CHECK (once per service with a `build` source: the check of its Build's image before the deploy). A string, not an enum, so a new check never breaks a client: accept values not listed here. Log lines of the check carry the same value in `step_name`.  | 
**status** | [**models::StepMetricStatusEnum**](StepMetricStatusEnum.md) |  | 
**duration_sec** | **i32** | The duration of the check in seconds, rounded down (0 means under a second). | 
**started_at** | Option<**String**> | The time at which the check started. | [optional]
**service_id** | Option<**uuid::Uuid**> | The service the check ran for. Only set on GIT_CHECK and IMAGE_CHECK. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


