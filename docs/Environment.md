# Environment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**name** | **String** | name is case insensitive | 
**organization** | [**models::ReferenceObject**](ReferenceObject.md) |  | 
**project** | [**models::ReferenceObject**](ReferenceObject.md) |  | 
**last_updated_by** | Option<**uuid::Uuid**> | uuid of the user that made the last update | [optional]
**cloud_provider** | [**models::EnvironmentAllOfCloudProvider**](EnvironmentAllOfCloudProvider.md) |  | 
**mode** | [**models::EnvironmentModeEnum**](EnvironmentModeEnum.md) |  | 
**cluster_id** | **uuid::Uuid** |  | 
**cluster_name** | Option<**String**> |  | [optional]
**expires_at** | Option<**String**> | Date after which the environment is automatically deleted. Null when the environment never expires, which is the case for every environment except the throwaway ones created for a single agentic workflow run. | [optional][readonly]
**routing_capabilities** | Option<[**models::RoutingCapabilitiesResponse**](RoutingCapabilitiesResponse.md)> |  | [optional]
**isolated** | Option<**bool**> | Whether the environment asks for network isolation: an ingress NetworkPolicy that blocks new connections from other environments. Clones and preview environments copy it from their source. It says what is asked, not what the cluster has now: see `getEnvironmentNetworkIsolationStatus`. | [optional][readonly]
**isolation_open_ports** | Option<[**Vec<models::EnvironmentNetworkIsolationOpenPort>**](EnvironmentNetworkIsolationOpenPort.md)> | The ports opened to every source, per service, as set with `editEnvironment`. Empty when none. Clones keep the entries of the services they copy, with the clone's service ids. | [optional][readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


