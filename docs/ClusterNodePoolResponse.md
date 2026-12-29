# ClusterNodePoolResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**name** | **String** | Name of the pool, unique on the cluster: lowercase letters, digits and `-`, starting with a letter and ending with a letter or a digit, at most 32 characters. It becomes the node pool's name in Kubernetes (`karpenter.sh/nodepool`) and can't change after creation. Reserved, and refused: `stable`, `default`, `gpu`, `cronjob`, and any name starting with `qovery-` or `karpenter`. | 
**description** | Option<**String**> | Free text shown to the cluster's users. Absent means no description. | [optional]
**requirements** | [**Vec<models::KarpenterNodePoolRequirement>**](KarpenterNodePoolRequirement.md) | Which instances the pool's nodes may use. Keys `InstanceFamily`, `InstanceSize` and `Arch` only. At least one instance type of the cluster's region must match, and none of the matching ones may have a GPU. | 
**limits** | [**models::KarpenterNodePoolLimits**](KarpenterNodePoolLimits.md) | Total resources the pool's nodes may add up to. `enabled` must be true, with `max_cpu_in_vcpu` at least 6 and `max_memory_in_gibibytes` at least 6. | 
**consolidation** | Option<[**models::KarpenterNodePoolConsolidation**](KarpenterNodePoolConsolidation.md)> | Consolidation window of the pool, with the same rules as on the built-in node pools. | [optional]
**consolidate_after** | Option<**String**> | Time to wait before consolidating empty or underutilized nodes (e.g., 1m, 10m, 1h). Maximum: 24h, the same rule as on the built-in node pools. | [optional]
**spot_enabled** | **bool** | Whether the pool runs on spot instances. Set per pool: it never follows the cluster's deprecated top-level `spot_enabled`. | 
**labels** | Option<**std::collections::HashMap<String, String>**> | Kubernetes labels set on every node of the pool, at most 20. A service selects the pool by its name (`karpenter.sh/nodepool`) or by one of these labels. Keys are Kubernetes qualified names (an optional DNS prefix, then `/` and a name of at most 63 characters), outside the reserved domains `kubernetes.io`, `k8s.io`, `karpenter.sh`, `karpenter.k8s.aws` and `qovery.com` (and their subdomains) and the `nodepool/` prefix. Values are Kubernetes label values: empty, or at most 63 characters, starting and ending with a letter or a digit, with only letters, digits, `-`, `_` and `.` in between. | [optional]
**taints** | Option<[**Vec<models::ClusterNodePoolTaint>**](ClusterNodePoolTaint.md)> | Kubernetes taints set on every node of the pool, at most 10. | [optional]
**disk_size_in_gib** | Option<**i32**> | Disk size of each node of the pool, in GiB, from the cluster's minimum disk size up to 16384. `null` or absent means the cluster's disk size. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


