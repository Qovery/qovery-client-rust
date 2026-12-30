# \ClustersApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_cluster**](ClustersApi.md#create_cluster) | **POST** /organization/{organizationId}/cluster | Create a cluster
[**create_cluster_node_pool**](ClustersApi.md#create_cluster_node_pool) | **POST** /organization/{organizationId}/cluster/{clusterId}/nodePool | Create a custom node pool
[**create_self_managed_cluster**](ClustersApi.md#create_self_managed_cluster) | **POST** /v1/organization/{organizationId}/selfManagedCluster | Create a self-managed cluster run by the Qovery Operator
[**delete_cluster**](ClustersApi.md#delete_cluster) | **DELETE** /organization/{organizationId}/cluster/{clusterId} | Delete a cluster
[**delete_cluster_node_pool**](ClustersApi.md#delete_cluster_node_pool) | **DELETE** /organization/{organizationId}/cluster/{clusterId}/nodePool/{nodePoolName} | Delete a custom node pool
[**deploy_cluster**](ClustersApi.md#deploy_cluster) | **POST** /organization/{organizationId}/cluster/{clusterId}/deploy | Deploy a cluster
[**edit_cluster**](ClustersApi.md#edit_cluster) | **PUT** /organization/{organizationId}/cluster/{clusterId} | Edit a cluster
[**edit_cluster_advanced_settings**](ClustersApi.md#edit_cluster_advanced_settings) | **PUT** /organization/{organizationId}/cluster/{clusterId}/advancedSettings | Edit advanced settings
[**edit_cluster_dns_provider**](ClustersApi.md#edit_cluster_dns_provider) | **PUT** /cluster/{clusterId}/dnsProvider | Edit cluster DNS provider
[**edit_cluster_kubeconfig**](ClustersApi.md#edit_cluster_kubeconfig) | **PUT** /organization/{organizationId}/cluster/{clusterId}/kubeconfig | Edit cluster kubeconfig
[**edit_cluster_node_pool**](ClustersApi.md#edit_cluster_node_pool) | **PUT** /organization/{organizationId}/cluster/{clusterId}/nodePool/{nodePoolName} | Edit a custom node pool
[**edit_routing_table**](ClustersApi.md#edit_routing_table) | **PUT** /organization/{organizationId}/cluster/{clusterId}/routingTable | Edit routing table
[**get_cluster_advanced_settings**](ClustersApi.md#get_cluster_advanced_settings) | **GET** /organization/{organizationId}/cluster/{clusterId}/advancedSettings | Get advanced settings
[**get_cluster_advanced_settings_context**](ClustersApi.md#get_cluster_advanced_settings_context) | **GET** /v1/organization/{organizationId}/cluster/{clusterId}/advancedSettings/context | Get advanced settings context
[**get_cluster_analysis**](ClustersApi.md#get_cluster_analysis) | **GET** /clusters/{clusterId}/analysis/{analysisId} | Get cluster analysis
[**get_cluster_dns_provider**](ClustersApi.md#get_cluster_dns_provider) | **GET** /cluster/{clusterId}/dnsProvider | Get cluster DNS provider
[**get_cluster_kubeconfig**](ClustersApi.md#get_cluster_kubeconfig) | **GET** /organization/{organizationId}/cluster/{clusterId}/kubeconfig | Get cluster kubeconfig
[**get_cluster_kubernetes_events**](ClustersApi.md#get_cluster_kubernetes_events) | **GET** /cluster/{clusterId}/events | List Cluster Kubernetes Events
[**get_cluster_kubernetes_upgrade_status**](ClustersApi.md#get_cluster_kubernetes_upgrade_status) | **GET** /cluster/{clusterId}/kubernetesUpgradeStatus | Get the Kubernetes upgrade status of a cluster
[**get_cluster_logs**](ClustersApi.md#get_cluster_logs) | **GET** /cluster/{clusterId}/logs | Fetch cluster logs
[**get_cluster_metrics**](ClustersApi.md#get_cluster_metrics) | **GET** /cluster/{clusterId}/metrics | Fetch cluster metrics
[**get_cluster_node_pool**](ClustersApi.md#get_cluster_node_pool) | **GET** /organization/{organizationId}/cluster/{clusterId}/nodePool/{nodePoolName} | Get a custom node pool
[**get_cluster_status**](ClustersApi.md#get_cluster_status) | **GET** /organization/{organizationId}/cluster/{clusterId}/status | Get cluster status
[**get_default_cluster_advanced_settings**](ClustersApi.md#get_default_cluster_advanced_settings) | **GET** /defaultClusterAdvancedSettings | List default cluster advanced settings
[**get_eks_anywhere_cluster_jwt**](ClustersApi.md#get_eks_anywhere_cluster_jwt) | **GET** /organization/{organizationId}/cluster/{clusterId}/eks-anywhere/jwt | Get latest EKS Anywhere cluster JWT
[**get_environments_by_cluster_id**](ClustersApi.md#get_environments_by_cluster_id) | **GET** /cluster/{clusterId}/environments | List environments services by cluster id
[**get_installation_helm_values**](ClustersApi.md#get_installation_helm_values) | **GET** /organization/{organizationId}/cluster/{clusterId}/installationHelmValues | Get cluster helm values for self managed installation
[**get_latest_cluster_failure_context**](ClustersApi.md#get_latest_cluster_failure_context) | **GET** /cluster/{clusterId}/clusterFailureContext/latest | Get the latest cluster failure context
[**get_organization_cloud_provider_info**](ClustersApi.md#get_organization_cloud_provider_info) | **GET** /organization/{organizationId}/cluster/{clusterId}/cloudProviderInfo | Get cluster cloud provider info and credentials
[**get_organization_cluster_status**](ClustersApi.md#get_organization_cluster_status) | **GET** /organization/{organizationId}/cluster/status | List all clusters statuses
[**get_routing_table**](ClustersApi.md#get_routing_table) | **GET** /organization/{organizationId}/cluster/{clusterId}/routingTable | Get routing table
[**list_cluster_analyses**](ClustersApi.md#list_cluster_analyses) | **GET** /clusters/{clusterId}/analysis | List cluster analyses
[**list_cluster_analysis_logs**](ClustersApi.md#list_cluster_analysis_logs) | **GET** /clusters/{clusterId}/analysis/{analysisId}/logs | List cluster analysis logs
[**list_cluster_available_node_pools**](ClustersApi.md#list_cluster_available_node_pools) | **GET** /organization/{organizationId}/cluster/{clusterId}/nodePools | List the node pools of a cluster
[**list_cluster_logs**](ClustersApi.md#list_cluster_logs) | **GET** /organization/{organizationId}/cluster/{clusterId}/logs | List Cluster Logs
[**list_cluster_node_pools**](ClustersApi.md#list_cluster_node_pools) | **GET** /organization/{organizationId}/cluster/{clusterId}/nodePool | List custom node pools
[**list_eks_anywhere_commits**](ClustersApi.md#list_eks_anywhere_commits) | **GET** /organization/{organizationId}/cluster/{clusterId}/eks-anywhere/commits | List EKS Anywhere commits
[**list_organization_cluster**](ClustersApi.md#list_organization_cluster) | **GET** /organization/{organizationId}/cluster | List organization clusters
[**lock_cluster**](ClustersApi.md#lock_cluster) | **POST** /cluster/{clusterId}/lock | Lock Cluster
[**patch_cluster_advanced_settings**](ClustersApi.md#patch_cluster_advanced_settings) | **PATCH** /organization/{organizationId}/cluster/{clusterId}/advancedSettings | Change some advanced settings
[**specify_cluster_cloud_provider_info**](ClustersApi.md#specify_cluster_cloud_provider_info) | **POST** /organization/{organizationId}/cluster/{clusterId}/cloudProviderInfo | Specify cluster cloud provider info and credentials
[**start_cluster_analysis**](ClustersApi.md#start_cluster_analysis) | **POST** /clusters/{clusterId}/analysis | Start cluster analysis
[**stop_cluster**](ClustersApi.md#stop_cluster) | **POST** /organization/{organizationId}/cluster/{clusterId}/stop | Stop cluster
[**unlock_cluster**](ClustersApi.md#unlock_cluster) | **DELETE** /cluster/{clusterId}/lock | Unlock Cluster
[**update_eks_anywhere_commit**](ClustersApi.md#update_eks_anywhere_commit) | **PUT** /organization/{organizationId}/cluster/{clusterId}/eks-anywhere/commit | Update selected EKS Anywhere commit
[**update_karpenter_private_fargate_subnet_ids**](ClustersApi.md#update_karpenter_private_fargate_subnet_ids) | **PUT** /organization/{organizationId}/cluster/{clusterId}/karpenterPrivateSubnetIds | Update karpenter private fargate subnet ids
[**upgrade_cluster**](ClustersApi.md#upgrade_cluster) | **POST** /cluster/{clusterId}/upgrade | Upgrade a cluster



## create_cluster

> models::Cluster create_cluster(organization_id, cluster_request)
Create a cluster

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_request** | Option<[**ClusterRequest**](ClusterRequest.md)> |  |  |

### Return type

[**models::Cluster**](Cluster.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_cluster_node_pool

> models::ClusterNodePoolResponse create_cluster_node_pool(organization_id, cluster_id, cluster_node_pool_request)
Create a custom node pool

Creates a custom node pool on the cluster. Early access: creating and editing custom node pools is enabled per organization. Available only on AWS EKS clusters with Karpenter, at most 10 custom node pools per cluster. A custom pool is applied at the next cluster deployment: the cluster shows as out of date until then, and no deployment starts on its own. The cluster GET and PUT don't carry custom node pools.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_node_pool_request** | [**ClusterNodePoolRequest**](ClusterNodePoolRequest.md) |  | [required] |

### Return type

[**models::ClusterNodePoolResponse**](ClusterNodePoolResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_self_managed_cluster

> models::SelfManagedClusterResponse create_self_managed_cluster(organization_id, self_managed_cluster_request)
Create a self-managed cluster run by the Qovery Operator

Creates a self-managed cluster on an existing cloud credential of the organization: AWS, GCP or Scaleway, or an on-premise credential for any other Kubernetes (`provider` `ON_PREMISE`, `HETZNER`, `OVH`, `CIVO`, `ORACLE` or `IBM`, in region `on-premise`). The on-premise providers are not generally available yet: they are accepted for a short list of Qovery test organizations and answer 400 for the others. The organization's plan, subscription or payment can refuse the creation: it then answers 402 and creates nothing. On AWS the credential only needs ECR permissions for the cluster itself, including `ecr:DescribeRepositories` in `us-east-1`, which Qovery calls to check the credential whatever the cluster region; features that call other AWS services with the credential, such as managed databases or Terraform services using the cluster credentials, need more. Without `platform.templateKey` and `platform.templateVersion`, Qovery selects its self-managed platform template release and the response returns it: `\"platform\": {}` gives that release with its default configuration. Without `clusterInputs`, the cluster has no cluster inputs. The credential, including its registry access in the cluster region, and the platform configuration are checked before anything is created. One transaction then writes the cluster, its Qovery DNS and build providers, its default registry derived from the credential (ECR on AWS, Artifact Registry on GCP, Scaleway Container Registry on Scaleway), its initial deployment status, its platform configuration and its Qovery Operator enrollment. No registry can be derived from an on-premise credential: the cluster gets the registry given in `registry`, or an empty generic registry to configure with the container registry API before the first application deployment. Install the Operator next with the cluster's Operator bootstrap.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**self_managed_cluster_request** | [**SelfManagedClusterRequest**](SelfManagedClusterRequest.md) |  | [required] |

### Return type

[**models::SelfManagedClusterResponse**](SelfManagedClusterResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_cluster

> delete_cluster(organization_id, cluster_id, delete_mode, skip_reconcile)
Delete a cluster

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**delete_mode** | Option<[**ClusterDeleteMode**](ClusterDeleteMode.md)> |  |  |
**skip_reconcile** | Option<**bool**> | When true, skip the pre-destroy Terraform/Helm apply and tear down best-effort, tolerating already-absent resources. Not allowed with deleteMode=DELETE_QOVERY_CONFIG. |  |[default to false]

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_cluster_node_pool

> delete_cluster_node_pool(organization_id, cluster_id, node_pool_name)
Delete a custom node pool

Deletes the custom node pool. Its nodes go away at the next cluster deployment. Deleting works whether or not the organization is in the early access, but is refused while saved services still select the pool.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**node_pool_name** | **String** | Name of a custom node pool of the cluster | [required] |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deploy_cluster

> models::ClusterStatus deploy_cluster(organization_id, cluster_id, dry_run)
Deploy a cluster

allows to deploy a cluster

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**dry_run** | Option<**bool**> | default: false. Decide if the deployment of the cluster should be done in dry_run mode. Avoiding any changes |  |

### Return type

[**models::ClusterStatus**](ClusterStatus.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_cluster

> models::Cluster edit_cluster(organization_id, cluster_id, cluster_request)
Edit a cluster

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_request** | Option<[**ClusterRequest**](ClusterRequest.md)> |  |  |

### Return type

[**models::Cluster**](Cluster.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_cluster_advanced_settings

> models::ClusterAdvancedSettings edit_cluster_advanced_settings(organization_id, cluster_id, cluster_advanced_settings)
Edit advanced settings

Edit advanced settings by returning table of advanced settings.  A key of the body that names no cluster setting is ignored, and the 200 lists it in `warnings`. An old name of a setting is read into that setting, with no warning. The `warnings` of an answer sent back as a body is ignored.  A 400 saves nothing. Its `detail` is the first problem the checks found, worded as before `errors` existed. The codes in its `errors`: * `INVALID_TYPE`: the value doesn't read as the key's type, such as a text for an object or a   negative number for a key of 0 or more, or is `null` for a key that can't be null. A number   or boolean key reads `null` as 0 or false, refused only when that changes the stored value.   `key` is the setting's name, also when the body used an old one. * `INVALID_VALUE`: a check of the settings refused the value.  On a cluster the platform catalog manages (`is_catalog_managed`), only the few keys left to edit are saved: the others keep their stored value, with no warning. An error about a setting outside the few left to edit has `key` set to `\"\"` and a message that doesn't name it, and `related_keys` lists only settings left to edit.  A body that isn't a JSON object, or a refusal outside the settings checks, gets a 400 without `errors`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_advanced_settings** | Option<[**ClusterAdvancedSettings**](ClusterAdvancedSettings.md)> |  |  |

### Return type

[**models::ClusterAdvancedSettings**](ClusterAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_cluster_dns_provider

> models::ClusterDnsProviderResponse edit_cluster_dns_provider(cluster_id, cluster_dns_provider_request)
Edit cluster DNS provider

Update the DNS provider associated with a cluster. Requires an Enterprise plan. Cloudflare api_token and Route53 STATIC credentials aws_secret_access_key must be provided on every edit. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_dns_provider_request** | [**ClusterDnsProviderRequest**](ClusterDnsProviderRequest.md) |  | [required] |

### Return type

[**models::ClusterDnsProviderResponse**](ClusterDnsProviderResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_cluster_kubeconfig

> edit_cluster_kubeconfig(organization_id, cluster_id, body)
Edit cluster kubeconfig

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**body** | Option<**String**> |  |  |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/x-yaml
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_cluster_node_pool

> models::ClusterNodePoolResponse edit_cluster_node_pool(organization_id, cluster_id, node_pool_name, cluster_node_pool_edit_request)
Edit a custom node pool

Replaces every setting of the custom node pool with the request; the name can't change. Early access: creating and editing custom node pools is enabled per organization. A custom pool is applied at the next cluster deployment: the cluster shows as out of date until then, and no deployment starts on its own. The cluster GET and PUT don't carry custom node pools.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**node_pool_name** | **String** | Name of a custom node pool of the cluster | [required] |
**cluster_node_pool_edit_request** | [**ClusterNodePoolEditRequest**](ClusterNodePoolEditRequest.md) |  | [required] |

### Return type

[**models::ClusterNodePoolResponse**](ClusterNodePoolResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_routing_table

> models::ClusterRoutingTable edit_routing_table(organization_id, cluster_id, cluster_routing_table_request)
Edit routing table

Edit routing table by returning updated table.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_routing_table_request** | Option<[**ClusterRoutingTableRequest**](ClusterRoutingTableRequest.md)> |  |  |

### Return type

[**models::ClusterRoutingTable**](ClusterRoutingTable.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_advanced_settings

> models::ClusterAdvancedSettings get_cluster_advanced_settings(organization_id, cluster_id)
Get advanced settings

Get the list and values of the advanced settings of the cluster. Default values for each setting are available in [our documentation](https://hub.qovery.com/docs/using-qovery/configuration/cluster-advanced-settings/) 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterAdvancedSettings**](ClusterAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_advanced_settings_context

> models::AdvancedSettingsContextResponse get_cluster_advanced_settings_context(organization_id, cluster_id)
Get advanced settings context

What the cluster's advanced settings page needs beside the values `getClusterAdvancedSettings` returns: each key's default on this cluster, which keys are locked and why, what the cluster refuses on a key, when each key last changed, and a summary of the custom certificate. Only the keys with something to say are listed. Requires ADMIN role on the cluster. `organizationId` must be the cluster's organization: another one answers 403. Answers 500 when the settings definitions can't be read. The answer depends on the caller's roles and is never cached.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::AdvancedSettingsContextResponse**](AdvancedSettingsContextResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_analysis

> models::ClusterAnalysisResponse get_cluster_analysis(cluster_id, analysis_id)
Get cluster analysis

Returns metadata and status for one cluster analysis execution.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**analysis_id** | **uuid::Uuid** | Cluster analysis ID | [required] |

### Return type

[**models::ClusterAnalysisResponse**](ClusterAnalysisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_dns_provider

> models::ClusterDnsProviderResponse get_cluster_dns_provider(cluster_id)
Get cluster DNS provider

Retrieve the DNS provider currently associated with a cluster. Requires VIEWER role.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterDnsProviderResponse**](ClusterDnsProviderResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_kubeconfig

> String get_cluster_kubeconfig(organization_id, cluster_id, with_token_from_cli, read_only)
Get cluster kubeconfig

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**with_token_from_cli** | Option<**bool**> | If true, the user auth part will have an exec command with qovery cli |  |
**read_only** | Option<**bool**> | If true, the kubeconfig exec plugin will request a read-only token backed by a Kubernetes ServiceAccount with the view ClusterRole |  |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/x-yaml, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_kubernetes_events

> models::GetClusterKubernetesEvents200Response get_cluster_kubernetes_events(cluster_id, from_date_time, to_date_time, node_name, pod_name, reporting_component)
List Cluster Kubernetes Events

List Cluster Kubernetes Events

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**from_date_time** | **String** | The start date time to fetch events from, following ISO-8601 format.   The `+` character must be escaped (`%2B`)  | [required] |
**to_date_time** | **String** | The end date time to fetch events from, following ISO-8601 format.   The `+` character must be escaped (`%2B`)  | [required] |
**node_name** | Option<**String**> | The name of the node to fetch event from |  |
**pod_name** | Option<**String**> | The name of the pod to fetch event from |  |
**reporting_component** | Option<**String**> | The name of the reporting component used to filter events. |  |

### Return type

[**models::GetClusterKubernetesEvents200Response**](get_cluster_kubernetes_events_200_response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_kubernetes_upgrade_status

> models::ClusterKubernetesUpgradeStatusResponse get_cluster_kubernetes_upgrade_status(cluster_id)
Get the Kubernetes upgrade status of a cluster

What Qovery observes on an on-premise cluster's nodes: the Kubernetes distribution and version, the latest etcd snapshots RKE2 recorded, whether `POST /cluster/{clusterId}/upgrade` can upgrade the cluster now (and why not), and the cluster's latest upgrade, node by node. Qovery refreshes what it observes about every 10 minutes, without a deployment. Every cluster answers: on a cluster Qovery doesn't observe, `distribution` is `NOT_REPORTED`. The response holds no node address, annotation, S3 bucket, endpoint or credential. Requires VIEWER role. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterKubernetesUpgradeStatusResponse**](ClusterKubernetesUpgradeStatusResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_logs

> models::ClusterLogsResponse get_cluster_logs(cluster_id, endpoint, query, start, end, limit, since, step, interval, direction, time)
Fetch cluster logs

Fetch cluster logs

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **String** |  | [required] |
**endpoint** | **String** |  | [required] |
**query** | **String** |  | [required] |
**start** | Option<**String**> |  |  |
**end** | Option<**String**> |  |  |
**limit** | Option<**String**> |  |  |
**since** | Option<**String**> |  |  |
**step** | Option<**String**> |  |  |
**interval** | Option<**String**> |  |  |
**direction** | Option<**String**> |  |  |
**time** | Option<**String**> |  |  |

### Return type

[**models::ClusterLogsResponse**](ClusterLogsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_metrics

> models::ClusterMetricsResponse get_cluster_metrics(cluster_id, endpoint, query, start, end, step, time, timeout, dedup, partial_response, max_source_resolution, engine, analyze, board_short_name, metric_short_name, trace_id, range)
Fetch cluster metrics

Fetch cluster metrics.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**endpoint** | **String** |  | [required] |
**query** | **String** |  | [required] |
**start** | Option<**String**> |  |  |
**end** | Option<**String**> |  |  |
**step** | Option<**String**> |  |  |
**time** | Option<**String**> |  |  |
**timeout** | Option<**String**> |  |  |
**dedup** | Option<**String**> |  |  |
**partial_response** | Option<**String**> |  |  |
**max_source_resolution** | Option<**String**> |  |  |
**engine** | Option<**String**> |  |  |
**analyze** | Option<**String**> |  |  |
**board_short_name** | Option<**String**> |  |  |
**metric_short_name** | Option<**String**> |  |  |
**trace_id** | Option<**String**> |  |  |
**range** | Option<**String**> |  |  |

### Return type

[**models::ClusterMetricsResponse**](ClusterMetricsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_node_pool

> models::ClusterNodePoolResponse get_cluster_node_pool(organization_id, cluster_id, node_pool_name)
Get a custom node pool

Returns one custom node pool of the cluster, as stored. Available only on AWS EKS clusters with Karpenter. Early access: creating and editing custom node pools is enabled per organization; reading always works.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**node_pool_name** | **String** | Name of a custom node pool of the cluster | [required] |

### Return type

[**models::ClusterNodePoolResponse**](ClusterNodePoolResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_cluster_status

> models::ClusterStatus get_cluster_status(organization_id, cluster_id)
Get cluster status

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterStatus**](ClusterStatus.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_default_cluster_advanced_settings

> models::ClusterAdvancedSettings get_default_cluster_advanced_settings()
List default cluster advanced settings

Default values for each setting are available in [our documentation](https://hub.qovery.com/docs/using-qovery/configuration/cluster-advanced-settings/)

### Parameters

This endpoint does not need any parameter.

### Return type

[**models::ClusterAdvancedSettings**](ClusterAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_eks_anywhere_cluster_jwt

> models::EksAnywhereClusterJwtResponse get_eks_anywhere_cluster_jwt(organization_id, cluster_id)
Get latest EKS Anywhere cluster JWT

Returns the latest valid JWT currently used for engine deployments for the specified EKS Anywhere cluster.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::EksAnywhereClusterJwtResponse**](EksAnywhereClusterJwtResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_environments_by_cluster_id

> models::ClusterEnvironmentResponseList get_environments_by_cluster_id(cluster_id)
List environments services by cluster id

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **String** |  | [required] |

### Return type

[**models::ClusterEnvironmentResponseList**](ClusterEnvironmentResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_installation_helm_values

> String get_installation_helm_values(organization_id, cluster_id)
Get cluster helm values for self managed installation

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

**String**

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/x-yaml, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_latest_cluster_failure_context

> models::ClusterFailureContextResponse get_latest_cluster_failure_context(cluster_id)
Get the latest cluster failure context

Get the latest cluster failure context

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterFailureContextResponse**](ClusterFailureContextResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_organization_cloud_provider_info

> models::ClusterCloudProviderInfo get_organization_cloud_provider_info(organization_id, cluster_id)
Get cluster cloud provider info and credentials

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterCloudProviderInfo**](ClusterCloudProviderInfo.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_organization_cluster_status

> models::ClusterStatusResponseList get_organization_cluster_status(organization_id)
List all clusters statuses

Returns a list of clusters with only their id and status.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |

### Return type

[**models::ClusterStatusResponseList**](ClusterStatusResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_routing_table

> models::ClusterRoutingTable get_routing_table(organization_id, cluster_id)
Get routing table

Retrieve network routing table where each line corresponds to a route between a destination and a target.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterRoutingTable**](ClusterRoutingTable.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_cluster_analyses

> models::ClusterAnalysisResponseList list_cluster_analyses(cluster_id)
List cluster analyses

Lists previous analysis executions for the cluster.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterAnalysisResponseList**](ClusterAnalysisResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_cluster_analysis_logs

> models::ClusterAnalysisLogResponseList list_cluster_analysis_logs(cluster_id, analysis_id)
List cluster analysis logs

Returns the persisted cluster analysis report/log lines in order.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**analysis_id** | **uuid::Uuid** | Cluster analysis ID | [required] |

### Return type

[**models::ClusterAnalysisLogResponseList**](ClusterAnalysisLogResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_cluster_available_node_pools

> models::ClusterNodePoolsResponse list_cluster_available_node_pools(organization_id, cluster_id)
List the node pools of a cluster

List the node pools a service on this cluster can use, as the value of its `node_pool`: `stable` and `default`, plus `gpu` while the Karpenter feature's `qovery_node_pools.gpu_override` is set and `cronjob` while `qovery_node_pools.cronjob_override` is set. Qovery's internal pools are not listed. Only EKS clusters with Karpenter have pools: on any other cluster, `results` is empty. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterNodePoolsResponse**](ClusterNodePoolsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_cluster_logs

> models::ClusterLogsResponseList list_cluster_logs(organization_id, cluster_id)
List Cluster Logs

List Cluster Logs. Deprecated: use listClusterDeploymentLogs instead to fetch the logs of a specific cluster deployment.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterLogsResponseList**](ClusterLogsResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_cluster_node_pools

> models::ClusterNodePoolResponseList list_cluster_node_pools(organization_id, cluster_id)
List custom node pools

Lists the custom node pools of the cluster, in addition to its built-in Karpenter node pools (stable, default, gpu, cronjob), which this route doesn't return. Available only on AWS EKS clusters with Karpenter. The cluster GET and PUT don't carry custom node pools: use these routes. Early access: creating and editing custom node pools is enabled per organization; listing always works.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterNodePoolResponseList**](ClusterNodePoolResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_eks_anywhere_commits

> models::CommitResponseList list_eks_anywhere_commits(organization_id, cluster_id)
List EKS Anywhere commits

Returns list of the last commits made on the repository linked to the EKS Anywhere cluster, filtered by the targeted YAML file when supported by provider.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::CommitResponseList**](CommitResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_organization_cluster

> models::ClusterResponseList list_organization_cluster(organization_id)
List organization clusters

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |

### Return type

[**models::ClusterResponseList**](ClusterResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## lock_cluster

> models::ClusterLock lock_cluster(cluster_id, cluster_lock_request)
Lock Cluster

Lock a Cluster

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **String** |  | [required] |
**cluster_lock_request** | Option<[**ClusterLockRequest**](ClusterLockRequest.md)> |  |  |

### Return type

[**models::ClusterLock**](ClusterLock.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## patch_cluster_advanced_settings

> models::ClusterAdvancedSettings patch_cluster_advanced_settings(organization_id, cluster_id, advanced_settings_patch_request)
Change some advanced settings

Saves only the keys of `changes` and `reset`: every other setting keeps its stored value. A key of `reset` goes back to its default for a new cluster of the same cloud provider, `kubernetes` type and `production` value. A body with no key in either saves nothing and returns the settings.  Put in `expected` the value you read for each key you change: when another save changed one since, nothing is saved and the API answers 409.  The settings are checked as they would be saved, with the rules of the PUT. Cluster administrator permission is required, as for the PUT.  The codes in the `errors` of a 400: * `INVALID_BODY`: the body isn't a JSON object of at most 1 MiB, without duplicate keys or   more than 10 levels of nesting, holding only `changes` (an object), `reset` (a list of   keys) and `expected` (an object); or a key is twice in `reset`. * `UNKNOWN_KEY`: `key`, as sent, is not a cluster setting. * `ALIAS_KEY`: the key sent is an old name of the setting `key`. * `CHANGED_AND_RESET`: the key is both in `changes` and in `reset`. * `EXPECTED_WITHOUT_CHANGE`: the key is in `expected` only. * `INVALID_TYPE`: the value doesn't have the key's type, or is `null` for a key that can't   be null. * `RESET_NOT_ALLOWED`: `k8s.deploy_api_gateway`, `k8s.remove_nginx` and   `k8s.use_api_gateway` can't be reset, only set in `changes`. * `NOT_EDITABLE`: the platform catalog manages the cluster (`is_catalog_managed`), and the   key is not one of the few left to edit there. * `INVALID_VALUE`: a check of the settings refused the value, or the `tls_key` of   `envoy.custom_certificate` is a `sha256:` fingerprint instead of the private key. On a   cluster the catalog manages, a check's error about a setting outside the few left to edit   has `key` set to `\"\"` and a message that doesn't name it, and `related_keys` lists only   settings left to edit.  A 500 means the stored settings can't be read: nothing was saved. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**advanced_settings_patch_request** | [**AdvancedSettingsPatchRequest**](AdvancedSettingsPatchRequest.md) |  | [required] |

### Return type

[**models::ClusterAdvancedSettings**](ClusterAdvancedSettings.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json, application/problem+json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## specify_cluster_cloud_provider_info

> models::ClusterCloudProviderInfo specify_cluster_cloud_provider_info(organization_id, cluster_id, cluster_cloud_provider_info_request)
Specify cluster cloud provider info and credentials

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_cloud_provider_info_request** | Option<[**ClusterCloudProviderInfoRequest**](ClusterCloudProviderInfoRequest.md)> |  |  |

### Return type

[**models::ClusterCloudProviderInfo**](ClusterCloudProviderInfo.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## start_cluster_analysis

> models::ClusterAnalysisResponse start_cluster_analysis(cluster_id, cluster_analysis_request)
Start cluster analysis

Starts a read-only analysis for the cluster. The result and logs can be retrieved later from the cluster analysis endpoints.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_analysis_request** | [**ClusterAnalysisRequest**](ClusterAnalysisRequest.md) |  | [required] |

### Return type

[**models::ClusterAnalysisResponse**](ClusterAnalysisResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## stop_cluster

> models::ClusterStatus stop_cluster(organization_id, cluster_id)
Stop cluster

Cluster stop has been requester.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterStatus**](ClusterStatus.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## unlock_cluster

> unlock_cluster(cluster_id)
Unlock Cluster

Unlock a cluster

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **String** |  | [required] |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: Not defined

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_eks_anywhere_commit

> models::EksAnywhereCommitResponse update_eks_anywhere_commit(organization_id, cluster_id, eks_anywhere_commit_request)
Update selected EKS Anywhere commit

Persist selected commit for an EKS Anywhere cluster.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**eks_anywhere_commit_request** | [**EksAnywhereCommitRequest**](EksAnywhereCommitRequest.md) |  | [required] |

### Return type

[**models::EksAnywhereCommitResponse**](EksAnywhereCommitResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_karpenter_private_fargate_subnet_ids

> update_karpenter_private_fargate_subnet_ids(organization_id, cluster_id, cluster_karpenter_private_subnet_ids_put_request)
Update karpenter private fargate subnet ids

Update karpenter private fargate subnet ids

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |
**cluster_karpenter_private_subnet_ids_put_request** | Option<[**ClusterKarpenterPrivateSubnetIdsPutRequest**](ClusterKarpenterPrivateSubnetIdsPutRequest.md)> |  |  |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## upgrade_cluster

> models::ClusterStatus upgrade_cluster(cluster_id)
Upgrade a cluster

allows to upgrade a cluster to next available kubernetes version  On an on-premise cluster attached to the Qovery Operator (`is_catalog_managed` true), in an organization where Kubernetes upgrades from Qovery are enabled, this call upgrades RKE2 clusters only, when `GET /cluster/{clusterId}/kubernetesUpgradeStatus` says `available`, to its `next_version`. Otherwise it answers 400 with that endpoint's `reason_message`. Every other cluster, an on-premise one with `is_catalog_managed` false included, keeps the behaviour above. On a cluster the new behaviour covers: * Before each run that upgrades a node, Qovery takes an etcd snapshot to the customer's own S3   bucket, the one set with etcd-s3 in the cluster's RKE2 configuration, and refuses to start   when it can't prove the snapshot is there. Qovery never holds the bucket's credentials. * It upgrades one node at a time, control plane nodes first, then workers, and stops when a   node doesn't come back, leaving that node cordoned. * A paused upgrade, whose run ran out of time, continues by itself, unless it is closed (see   `can_resume` in `GET /cluster/{clusterId}/kubernetesUpgradeStatus`). * The same call resumes a stopped or paused upgrade, or one whose run Qovery lost contact with,   to that upgrade's own target version, unless it is closed (see `can_resume`): the call then   starts a new upgrade, to `next_version`. * Qovery never restores a snapshot or downgrades a node: a restore from the snapshot is done by   hand. * The cluster needs at least 3 etcd members, and every control plane node must also run etcd:   a node that runs only etcd, or only the control plane, makes the upgrade unavailable.  Progress shows node by node in `GET /cluster/{clusterId}/kubernetesUpgradeStatus`. Requires ADMIN role. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**cluster_id** | **uuid::Uuid** | Cluster ID | [required] |

### Return type

[**models::ClusterStatus**](ClusterStatus.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

