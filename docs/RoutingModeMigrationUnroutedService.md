# RoutingModeMigrationUnroutedService

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** |  | 
**service_type** | [**models::RoutingModeMigrationServiceType**](RoutingModeMigrationServiceType.md) |  | 
**removed_variables** | **Vec<String>** | Names of the host variables the migration removes. Each is removed only if it exists, so a name listed here may not exist on the service. The environment router creates them again if the service gets a public port later. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


