# PodAccessCredentialResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **String** | Bearer credential for the cluster's Kubernetes API. It allows only the asked action, only on the pod `pod_name`, until `expires_at`. Keep it in memory only: never write it to disk, to a log or to any output.  | 
**expires_at** | **String** | When the credential stops working, at most 1 hour after the issue. The client closes its connection at that time. | 
**credential_id** | **String** | Id of the credential: the token's JTI. An identifier, not a secret. It shows in Qovery's audit log and in the cluster's Kubernetes audit log, so one entry can be matched with the other.  | 
**api_server_url** | **String** | URL of the cluster's Kubernetes API, taken from Qovery's own records of the cluster. | 
**certificate_authority_data** | **String** | CA of the cluster's Kubernetes API, base64-encoded PEM as in a kubeconfig's `certificate-authority-data`, taken from Qovery's own records of the cluster. Clients verify the API's TLS certificate against it and never skip that check.  | 
**cluster_id** | **uuid::Uuid** | Id of the service's cluster. | 
**namespace** | **String** | Kubernetes namespace of the service's environment, where the pod runs. | 
**pod_name** | **String** | Name of the pod the credential is pinned to, the one asked or the one Qovery picked. | 
**container_name** | **String** | Container to open in the pod, the one asked or the one Qovery picked. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


