# EnvironmentNetworkIsolationStatusResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**isolated** | **bool** | Whether the environment asks for network isolation, the requested value of the environment's `isolated`. | 
**state** | [**models::EnvironmentNetworkIsolationStateEnum**](EnvironmentNetworkIsolationStateEnum.md) |  | 
**reason** | Option<[**models::EnvironmentNetworkIsolationReasonEnum**](EnvironmentNetworkIsolationReasonEnum.md)> | Why the state is what it is. Null only with `APPLIED` when every rule is applied. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


