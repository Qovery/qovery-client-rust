# RoutingModeMigrationServiceChange

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** |  | 
**service_type** | [**models::RoutingModeMigrationServiceType**](RoutingModeMigrationServiceType.md) |  | 
**legacy_hostname** | **String** | Current Qovery hostname of the service's default port. Kept served until the service is deleted. | 
**legacy_hostnames** | **Vec<String>** | Every current Qovery hostname of the service, kept served until the service is deleted. `legacy_hostname` first, then one `<portName>-<legacy_hostname>` per public HTTP or gRPC port. Computed from the saved port configuration: a port renamed since the last deploy is listed under its new name, and the alias of its old name is not kept.  | 
**new_hostname** | **String** | The Qovery hostname the environment router serves for the service. | 
**variables** | [**Vec<models::RoutingModeMigrationVariableChange>**](RoutingModeMigrationVariableChange.md) | The service's `HOST_EXTERNAL` and `HOSTS_EXTERNAL` variables, moved to the new hostname. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


