# ClusterNodePoolTaint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **String** | A Kubernetes qualified name, outside the reserved domains of the pool's label keys, and not `nvidia.com/gpu` or under `node.kubernetes.io/` or `node.cloudprovider.kubernetes.io/`. | 
**value** | Option<**String**> | A Kubernetes label value: empty, or at most 63 characters, starting and ending with a letter or a digit, with only letters, digits, `-`, `_` and `.` in between. Absent means a taint with no value. | [optional]
**effect** | **Effect** | `NoSchedule`: only pods that tolerate the taint run on the pool's nodes. `PreferNoSchedule`: other pods go there only when no other node fits. (enum: NoSchedule, PreferNoSchedule) | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


