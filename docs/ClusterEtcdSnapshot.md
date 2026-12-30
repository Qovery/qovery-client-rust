# ClusterEtcdSnapshot

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | Option<**String**> | RKE2's name for the snapshot. One Qovery took before an upgrade run starts with `qovery-` and a UUID Qovery draws for that run, then RKE2 appends the node name and a Unix time: `qovery-<uuid>-<node>-<unix time>`. One of RKE2's scheduled snapshots is named `etcd-snapshot-<node>-<unix time>` by default. | [optional]
**taken_at** | Option<**String**> | When etcd took the snapshot. Null when RKE2 recorded no time. | [optional]
**storage** | Option<**Storage**> | Where RKE2 stored the snapshot. S3 for the S3 bucket set with etcd-s3 in the cluster's RKE2 configuration, LOCAL for the disk of the control plane node that took it. (enum: S3, LOCAL) | [optional]
**ready** | Option<**bool**> | True when RKE2 marks the snapshot ready to restore. | [optional]
**failed** | Option<**bool**> | True when RKE2 recorded an error for the snapshot. The error text is not exposed. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


