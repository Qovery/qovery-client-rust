# DeployAllRequestApplicationsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**application_id** | **uuid::Uuid** | id of the application to be deployed. | 
**git_commit_id** | Option<**String**> | Commit ID to deploy. Can be empty only if the service has been already deployed (in this case the service version won't be changed). Ignored for an application with an image source. Returns 400 for an application with a `build` source. An empty value counts as not sent.  | [optional]
**image_tag** | Option<**String**> | Image tag to deploy, for an application with an image source. When not sent, the stored tag is deployed. Sending it for an application with a Git repository source returns 400. An empty value counts as not sent. For an application with a `build` source, it is a pinned tag and must be in the Build's history, else 400 (see `BuildSource`).  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


