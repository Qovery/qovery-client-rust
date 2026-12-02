# RoutingModeMigrationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dry_run** | **bool** | `true` when nothing was changed. `false` when the migration is committed and its deploy is queued. | 
**blockers** | [**Vec<models::RoutingModeMigrationBlocker>**](RoutingModeMigrationBlocker.md) | Why the migration cannot run now. The migration runs only when this is empty. Always empty when `dry_run` is `false`. | 
**services** | [**Vec<models::RoutingModeMigrationServiceChange>**](RoutingModeMigrationServiceChange.md) | The services with a public HTTP or gRPC port, which move to the environment router. Sorted by `service_id`. | 
**unrouted_services** | [**Vec<models::RoutingModeMigrationUnroutedService>**](RoutingModeMigrationUnroutedService.md) | The services with a router but no public HTTP or gRPC port. They do not join the environment router and lose their host variables. Sorted by `service_id`. | 
**services_with_pending_changes** | **Vec<uuid::Uuid>** | IDs of the services not up to date (out of date or never deployed). The migration redeploys the whole environment, so their pending changes are deployed with it. Services skipped from deployment are left out. Sorted. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


