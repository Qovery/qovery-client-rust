# EnvironmentEditRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | Option<**String**> |  | [optional]
**mode** | Option<[**models::CreateEnvironmentModeEnum**](CreateEnvironmentModeEnum.md)> |  | [optional]
**isolated** | Option<**bool**> | When true, Qovery applies an ingress NetworkPolicy to the environment's namespace that blocks new connections from other environments. Its own services and Qovery's gateway and metrics still reach it. When absent, the current value is kept. A change takes effect at the next deploy or restart. Turning it on (`true` while the environment isn't isolated) answers 400 while the cluster's engine doesn't apply isolation yet, and on an environment with apps discovered by ArgoCD. Sending `true` again on an isolated environment is accepted, so a client can send its full state on every edit. On an environment with apps discovered by ArgoCD, the status never says `APPLIED`: see the reason `ARGOCD_DISCOVERED`.  | [optional]
**isolation_open_ports** | Option<[**Vec<models::EnvironmentNetworkIsolationOpenPort>**](EnvironmentNetworkIsolationOpenPort.md)> | Ports of this environment's services that take new connections from outside the environment while it is isolated, at most 10. When absent, the current list is kept; `[]` clears it. Each entry opens one port of one service of this environment to every source that can reach that service's pods: other pods of the cluster and any address that can reach the pods. The other services of the environment don't get it. A service's public TCP and UDP ports are already open: list only the ports that must take connections from outside the environment without being public. For an agent that runs on the cluster, such as a monitoring or logging agent, add its namespace to the cluster's advanced setting `network.isolation.allowed_namespaces` instead. Used only while the environment is isolated. A change takes effect at the next deploy or restart. Answers 400 on a port outside 1-65535, a protocol other than TCP or UDP, more than 10 entries, or a `service_id` that isn't a service of this environment. A repeated entry is kept once. A service whose public and listed ports reach more than 24 port and protocol pairs fails its isolated deploy.  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


