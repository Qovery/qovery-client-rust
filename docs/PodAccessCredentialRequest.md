# PodAccessCredentialRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | [**models::PodAccessCredentialAction**](PodAccessCredentialAction.md) |  | 
**pod_name** | Option<**String**> | Name of the pod to open. When not sent, Qovery picks the oldest Running pod of the service. A pod that is not one of the service's pods answers 409 with reason `no_pod`.  | [optional]
**container_name** | Option<**String**> | Container the client opens in the pod. When not sent, the pod's first container that is not Qovery's job output container. A container the pod doesn't have answers 409 with reason `no_pod`. The credential is pinned to the pod, not to a container: this field only picks the container the response names.  | [optional]
**duration_seconds** | Option<**i32**> | How long the credential stays valid, in seconds. When not sent, 3600 (1 hour). Qovery clamps it to 600..3600 and never rejects it for its range: `expires_at` gives the expiry it set.  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


