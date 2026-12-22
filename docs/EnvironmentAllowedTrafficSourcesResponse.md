# EnvironmentAllowedTrafficSourcesResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | The id of this environment's cluster. | 
**cluster_name** | **String** | The name of this environment's cluster. | 
**isolation** | [**models::EnvironmentNetworkIsolationStatusResponse**](EnvironmentNetworkIsolationStatusResponse.md) | This environment's network isolation status, as `getEnvironmentNetworkIsolationStatus` returns it. The list is used only while the environment is isolated. When an edit changes the sources the list resolves to and isolation is on, the status becomes `PENDING_REDEPLOY` with `SETTINGS_CHANGED` until the next deploy or restart, when the status precedence allows it: `CLUSTER_NOT_SUPPORTED`, `ARGOCD_DISCOVERED`, `KILL_SWITCH_ON`, `NEVER_DEPLOYED`, `LAST_DEPLOYMENT_FAILED`, then `ENGINE_OUTDATED` or `ENGINE_VERSION_UNKNOWN` while the sources are held back from the engine, still win, in that order. An edit that resolves to the same sources, such as adding a project with no eligible environment on the cluster, changes nothing. | 
**sources** | [**Vec<models::AllowedTrafficSourceResponse>**](AllowedTrafficSourceResponse.md) | This environment's own entries. Order is not significant. | 
**removed_since_last_deploy** | [**Vec<models::AllowedTrafficSourceRemovedResponse>**](AllowedTrafficSourceRemovedResponse.md) | Sources that the list, as it resolves now, no longer holds, and that a deploy or restart that carried this environment's rules sent: the last one that succeeded on an engine that applies them, or any later one. With no such success yet, all of them count. A failed deploy or restart can apply its rules before it fails, so a source any of them sent may still connect: it is listed until the next deploy or restart that carried this environment's rules without it and succeeded on an engine that applies them. Listed whenever an isolation policy may still be in place, `ARGOCD_DISCOVERED` included. Empty while the status is `NOT_APPLIED` with `ISOLATION_OFF`, `KILL_SWITCH_ON` or `CLUSTER_NOT_SUPPORTED`, where no policy is left. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


