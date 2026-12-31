# OrganizationAnomalyResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** | Id of the anomaly. | 
**kind** | [**models::OrganizationAnomalyKind**](OrganizationAnomalyKind.md) |  | 
**tone** | [**models::OrganizationAnomalyTone**](OrganizationAnomalyTone.md) |  | 
**created_at** | **String** | When Qovery recorded the anomaly. The `fromTimestamp` and `toTimestamp` filters of `listOrganizationAnomalies` apply to it. | 
**summary** | **String** | One sentence in English that says what was observed, written by Qovery from the observed values. Display it as plain text; it holds no markup. | 
**credential** | Option<[**models::OrganizationAnomalyResponseCredential**](OrganizationAnomalyResponseCredential.md)> |  | [optional]
**window** | [**models::OrganizationAnomalyResponseWindow**](OrganizationAnomalyResponseWindow.md) |  | 
**facts** | Option<[**models::OrganizationAnomalyResponseFacts**](OrganizationAnomalyResponseFacts.md)> |  | [optional]
**targets** | [**Vec<models::OrganizationAnomalyResponseTargetsInner>**](OrganizationAnomalyResponseTargetsInner.md) | The resources the anomaly names, by type and id only; read their names with their own routes. Can be empty. | 
**review_filter** | [**models::OrganizationAnomalyResponseReviewFilter**](OrganizationAnomalyResponseReviewFilter.md) |  | 
**partial_coverage** | **bool** | `true` when part of the activity in `window` may not have been recorded, so the counts can be lower than what happened. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


