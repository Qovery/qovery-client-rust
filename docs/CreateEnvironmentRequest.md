# CreateEnvironmentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | name is case insensitive | 
**cluster** | Option<**uuid::Uuid**> |  | [optional]
**mode** | Option<[**models::CreateEnvironmentModeEnum**](CreateEnvironmentModeEnum.md)> |  | [optional]
**isolated** | Option<**bool**> | When true, Qovery applies an ingress NetworkPolicy to the environment's namespace that blocks new connections from other environments. Its own services and Qovery's gateway and metrics still reach it. When absent, the value comes from the cluster's advanced setting `network.isolation.new_environments_isolated`, read once at creation. Takes effect at the first deployment. `true` answers 400 while the cluster's engine doesn't apply isolation yet. On a cluster kind that doesn't support isolation, `true` is stored and `getEnvironmentNetworkIsolationStatus` returns the reason `CLUSTER_NOT_SUPPORTED`.  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


