# KarpenterGpuNodePoolOverride

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consolidation** | Option<[**models::KarpenterNodePoolConsolidation**](KarpenterNodePoolConsolidation.md)> |  | [optional]
**limits** | Option<[**models::KarpenterNodePoolLimits**](KarpenterNodePoolLimits.md)> |  | [optional]
**requirements** | Option<[**Vec<models::KarpenterNodePoolRequirement>**](KarpenterNodePoolRequirement.md)> |  | [optional]
**disk_size_in_gib** | Option<**i32**> |  | [optional][default to 100]
**disk_iops** | Option<**i32**> | Unit is operation/seconds. The disk IOPS to be used for the GPU node pool configuration | [optional]
**disk_throughput** | Option<**i32**> | Unit is in MB/s. The disk throughput to be used for the GPU node pool configuration | [optional]
**spot_enabled** | Option<**bool**> |  | [optional][default to false]
**consolidate_after** | Option<**String**> | Time to wait before consolidating empty or underutilized nodes (e.g., 1m, 10m, 1h). Maximum: 24h | [optional]
**capacity_reservation_ids** | Option<**HashSet<String>**> | EC2 On-Demand Capacity Reservation ids the GPU node pool launches its nodes into. AWS EKS clusters only, and `spot_enabled` must be false when the list is not empty. On update, leaving the field out or sending `null` keeps the saved ids; an empty list clears them. The setting applies at the next cluster update. Adding ids moves no running node: GPU nodes launched afterwards go into the reservation. Removing or changing ids replaces the GPU nodes running in a reservation that is no longer listed, each new node starting before the old one is drained. A reservation that matches no launch (other zone, other instance type, expired) is skipped silently and the nodes fall back to on-demand capacity. The server enforces these rules and rejects a request that breaks them. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


