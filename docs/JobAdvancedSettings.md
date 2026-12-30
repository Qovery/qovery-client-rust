# JobAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**warnings** | Option<[**Vec<models::AdvancedSettingsWarning>**](AdvancedSettingsWarning.md)> | The keys of a PUT body that name no setting, which the save ignored. Sent only in the 200 of a PUT that ignored keys: absent everywhere else. The API ignores it in a request body, so an answer can be sent back as it is. | [optional][readonly]
**build_timeout_max_sec** | Option<**i32**> | define the max timeout for the build | [optional]
**build_cpu_max_in_milli** | Option<**i32**> | define the max cpu resources (in milli) | [optional]
**build_ram_max_in_gib** | Option<**i32**> | define the max ram resources (in gib) | [optional]
**build_disable_buildkit_cache** | Option<**bool**> | disable buildkit registry cache during build | [optional]
**build_skip_git_submodules** | Option<**bool**> | skip git submodules update when cloning the repository | [optional]
**build_ephemeral_storage_in_gib** | Option<**i32**> | Ephemeral storage for the build (in GiB) | [optional]
**deployment_termination_grace_period_seconds** | Option<**i32**> | define how long in seconds an application is supposed to be stopped gracefully | [optional]
**deployment_affinity_node_required** | Option<**std::collections::HashMap<String, String>**> | Set pod placement on specific Kubernetes nodes labels. Its `karpenter.sh/nodepool` entry is the service's `node_pool`: prefer that field.  | [optional]
**job_delete_ttl_seconds_after_finished** | Option<**i32**> |  | [optional]
**cronjob_concurrency_policy** | Option<**String**> |  | [optional]
**cronjob_failed_jobs_history_limit** | Option<**i32**> |  | [optional]
**cronjob_success_jobs_history_limit** | Option<**i32**> |  | [optional]
**security_service_account_name** | Option<**String**> | Allows you to set an existing Kubernetes service account name  | [optional]
**security_automount_service_account_token** | Option<**bool**> | Automount Kubernetes service account token to have access to Kubernetes API from pods  | [optional]
**security_read_only_root_filesystem** | Option<**bool**> | Mounts the container's root filesystem as read-only  | [optional]
**resources_override_limit_cpu_in_milli** | Option<**i32**> | The most CPU one instance of the service may use, in millicores (1000 is one vCPU). It must be at least the CPU the service reserves, or -1 to remove the limit: the instance may then use all the CPU of its node. `null` (the default): the CPU the service reserves. Setting it needs the cluster setting `allow_service_cpu_overcommit` to be true.  | [optional]
**resources_override_limit_ram_in_mib** | Option<**i32**> | The most memory one instance of the service may use, in MiB: above it, the instance is killed. It must be at least the memory the service reserves. `null` (the default): the memory the service reserves. Setting it needs the cluster setting `allow_service_ram_overcommit` to be true.  | [optional]
**network_dns_ndots** | Option<**i32**> | The DNS `ndots` option of the service's pods: a name with fewer dots than this is first looked up with the cluster's search domains appended. A value of 1 saves DNS queries for a service that mostly calls outside domains. `null` (the default): the Kubernetes default, 5.  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


