# OrganizationAccessHistoryIpAddressResponseList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from** | **String** | Start of the period used, after the default and the clamping to the retention. With a `continueToken`, the first page's `from`. | 
**to** | **String** | End of the period used, after the default and the clamping to the retention. With a `continueToken`, the first page's `to`. Equal to `from` when clamping left the period empty. | 
**retention_days** | **i32** | How many days of history are kept, 30. Older hours are deleted and never returned. | 
**limit_reached** | **bool** | True when the period holds at least one overflow row: some requests past the hourly limits are counted without their IP address and client. Filters other than the period don't change it. | 
**next_page_token** | Option<**String**> | Pass it as `continueToken` for the next page, with older results. Null on the last page. | [optional]
**previous_page_token** | Option<**String**> | Pass it as `continueToken` for the previous page, with more recent results. Null on the first page. | [optional]
**results** | [**Vec<models::OrganizationAccessHistoryIpAddress>**](OrganizationAccessHistoryIpAddress.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


