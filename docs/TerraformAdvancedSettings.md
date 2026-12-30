# TerraformAdvancedSettings

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**warnings** | Option<[**Vec<models::AdvancedSettingsWarning>**](AdvancedSettingsWarning.md)> | The keys of a PUT body that name no setting, which the save ignored. Sent only in the 200 of a PUT that ignored keys: absent everywhere else. The API ignores it in a request body, so an answer can be sent back as it is. | [optional][readonly]
**build_timeout_max_sec** | Option<**i32**> | define the max timeout for the build | [optional]
**build_cpu_max_in_milli** | Option<**i32**> | define the max cpu resources (in milli) | [optional]
**build_ram_max_in_gib** | Option<**i32**> | define the max ram resources (in gib) | [optional]
**build_ephemeral_storage_in_gib** | Option<**i32**> | Ephemeral storage for the build (in GiB) | [optional]
**build_disable_buildkit_cache** | Option<**bool**> | Disables the BuildKit registry cache during the build: each build starts from scratch instead of reusing the layers of earlier builds. Defaults to false. Set `disable_buildkit_cache` of the service's build settings instead.  | [optional]
**build_skip_git_submodules** | Option<**bool**> | skip git submodules update when cloning the repository | [optional]
**deployment_termination_grace_period_seconds** | Option<**i32**> | define how long in seconds an application is supposed to be stopped gracefully | [optional]
**deployment_affinity_node_required** | Option<**std::collections::HashMap<String, String>**> | Set pod placement on specific Kubernetes nodes labels. Its `karpenter.sh/nodepool` entry is the service's `node_pool`: prefer that field.  | [optional]
**security_service_account_name** | Option<**String**> | Allows you to set an existing Kubernetes service account name  | [optional]
**security_read_only_root_filesystem** | Option<**bool**> | Mounts the container's root filesystem as read-only  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


