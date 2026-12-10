# PodAccessCredentialErrorResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reason** | **String** | Why no credential was issued, as a stable code. Today's reasons on 409: - `flag_off`: direct pod access is not turned on for the organization; - `setting_off`: the cluster's `k8s.api.pod_access.enabled` is off; - `unsupported_cluster`: not a managed AWS EKS cluster, not catalog-managed, on Kubernetes 1.30 or later, or Qovery has no API URL and CA for it; - `unsupported_service`: the service is not an application or a container; - `agent_absent`: the cluster's agent is not connected; - `agent_unsupported`: the cluster's agent can't issue credentials, because of its version or because its checks of the cluster failed; - `agent_timeout`: the cluster's agent didn't answer within 8 seconds; - `environment_not_ready`: the environment isn't prepared yet: redeploy it once after the setting is turned on; - `no_pod`: the service has no Running pod, or the pod or container asked is not one of the service's; - `pin_capacity`: the environment holds too many live credentials; - `agent_error`: the cluster's agent failed.  On 429 the reason is `rate_limited`. The list can grow, so it is not an enum: any reason, one the client doesn't know included, means \"use the Qovery relay and print the reason\".  | 
**message** | **String** | What failed and what the user can do, to show as is. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


