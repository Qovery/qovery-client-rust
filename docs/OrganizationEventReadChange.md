# OrganizationEventReadChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**models::OrganizationEventReadKind**](OrganizationEventReadKind.md) |  | 
**credential** | [**models::OrganizationEventReadCredential**](OrganizationEventReadCredential.md) |  | 
**first_read_at** | **String** | When the credential first read this data in the window. Later reads of the same data in the window are not recorded. | 
**window_start** | **String** | Start of the window, on a clock boundary. | 
**window_seconds** | **i32** | Length of the window, in seconds. 900 (15 minutes) by default. | 
**variables** | Option<[**Vec<models::OrganizationEventReadVariable>**](OrganizationEventReadVariable.md)> | The variables the read returned. Present when `kind` is `VARIABLES`. | [optional]
**items** | Option<[**Vec<models::OrganizationEventReadItem>**](OrganizationEventReadItem.md)> | The credentials or tokens the read returned. Present when `kind` is `CREDENTIALS` or `TOKENS`. | [optional]
**count** | Option<**i32**> | The number of entries the read returned, including those left out of a truncated list. Present with `variables` or `items`. | [optional]
**truncated** | Option<**bool**> | True when `variables` or `items` holds only the first 1,000 entries; `count` gives the full number. Present with `variables` or `items`. | [optional]
**summary** | Option<[**models::OrganizationEventReadSummary**](OrganizationEventReadSummary.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


