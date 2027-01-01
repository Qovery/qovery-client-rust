# OrganizationEventReadSummaryTargetsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_type** | Option<[**models::OrganizationEventTargetType**](OrganizationEventTargetType.md)> |  | [optional]
**target_ids** | Option<**Vec<uuid::Uuid>**> | Ids of the targets of this type read past the cap. | [optional]
**truncated** | Option<**bool**> | True when `target_ids` lists only part of the targets; `total` gives the full number. | [optional]
**total** | Option<**i32**> | The number of targets of this type read past the cap in the window. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


