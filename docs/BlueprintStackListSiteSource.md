# BlueprintStackListSiteSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | [**models::GitProviderEnum**](GitProviderEnum.md) |  | 
**name** | **String** | The repository's name on its Git provider. | 
**url** | **String** | The repository's address, without user info, query or fragment. | 
**branch** | **String** | The branch the Build builds. | 
**commit_id** | Option<**String**> | The commit the Build last built. Null before its first build. | [optional]
**commit_message** | Option<**String**> | That commit's message. Null before the Build's first build. | [optional]
**commit_author_name** | Option<**String**> | That commit's author. Null before the Build's first build. | [optional]
**commit_author_avatar_url** | Option<**String**> | That commit's author avatar. Null before the Build's first build, or when the Git provider gave none. | [optional]
**commit_page_url** | Option<**String**> | That commit's page on the Git provider. Null before the Build's first build, or when the Git provider gave none. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


