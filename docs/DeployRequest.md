# DeployRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**git_commit_id** | Option<**String**> | Commit ID to deploy, for an application with a Git repository source. When not sent, the stored commit is deployed. Sending it for an application with an image source, or for a service with a `build` source, returns 400. An empty value counts as not sent.  | [optional]
**image_tag** | Option<**String**> | Image tag to deploy, for an application with an image source. When not sent, the stored tag is deployed. Sending it for an application with a Git repository source returns 400. An empty value counts as not sent. For a service with a `build` source, it is a pinned tag and must be in the Build's history, else 400 (see `BuildSource`).  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


