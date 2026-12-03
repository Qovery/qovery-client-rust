# JobKedaScheduleResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**arguments** | **Vec<String>** |  | 
**entrypoint** | Option<**String**> | optional entrypoint when launching container | [optional]
**polling_interval_seconds** | **i32** | KEDA ScaledJob `pollingInterval`, in seconds. | 
**max_replica_count** | **i32** | Maximum number of jobs running at the same time. | 
**min_replica_count** | Option<**i32**> | Jobs kept running even without pending events. Absent means KEDA's default (0). | [optional]
**successful_jobs_history_limit** | Option<**i32**> | Finished successful jobs kept. Absent means 1. | [optional]
**failed_jobs_history_limit** | Option<**i32**> | Failed jobs kept. Absent means 1. | [optional]
**scaling_strategy** | Option<[**models::KedaJobScalingStrategy**](KedaJobScalingStrategy.md)> |  | [optional]
**multiple_scalers_calculation** | Option<[**models::KedaMultipleScalersCalculation**](KedaMultipleScalersCalculation.md)> |  | [optional]
**scalers** | [**Vec<models::KedaScalerResponse>**](KedaScalerResponse.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


