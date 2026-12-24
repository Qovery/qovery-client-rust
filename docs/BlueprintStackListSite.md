# BlueprintStackListSite

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | Option<**String**> | The HTTPS address the site is served at: the non-secret `url` output of the stack's member that has one (the CDN), as its last deploy reported it. Null before the CDN's first deploy. | [optional]
**source** | Option<[**models::BlueprintStackListSiteSource**](BlueprintStackListSiteSource.md)> | The Git source of the site. Null when the publisher's Build is gone. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


