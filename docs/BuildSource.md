# BuildSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**build_id** | **uuid::Uuid** | id of the Build, a service of kind `BUILD`. | 
**tag** | **String** | `latest`, or a pinned tag. - `latest` resolves to the Build's last image recorded by Qovery. - A pinned tag must be in the Build's history, else 400. - A service of a production environment accepts only a pinned tag: `latest` returns 400. This is checked when the source is set and again at each deployment, so the deployment of a service left on `latest` in an environment that became production, or was cloned into one, is refused.  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


