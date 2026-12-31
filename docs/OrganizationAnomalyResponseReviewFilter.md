# OrganizationAnomalyResponseReviewFilter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_timestamp** | Option<**String**> | Start of the activity, in Unix time in nanoseconds, as a decimal string. | [optional]
**to_timestamp** | Option<**String**> | End of the activity, in Unix time in nanoseconds, as a decimal string. | [optional]
**event_type** | Option<[**models::OrganizationEventType**](OrganizationEventType.md)> |  | [optional]
**target_type** | Option<[**models::OrganizationEventTargetType**](OrganizationEventTargetType.md)> |  | [optional]
**target_id** | Option<**uuid::Uuid**> | Id of the resource the activity is about. Set with `targetType`. | [optional]
**triggered_by** | Option<**String**> | Who triggered the activity, as the events show it (user name or API token). | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


