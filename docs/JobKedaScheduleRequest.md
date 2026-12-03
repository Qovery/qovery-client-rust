# JobKedaScheduleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**arguments** | Option<**Vec<String>**> | Arguments of the job's container. Omitted means none. | [optional]
**entrypoint** | Option<**String**> | optional entrypoint when launching container | [optional]
**polling_interval_seconds** | Option<**i32**> | KEDA ScaledJob `pollingInterval`, in seconds: how often KEDA checks the scalers for pending events. | [optional][default to 30]
**max_replica_count** | **i32** | KEDA ScaledJob `maxReplicaCount`: maximum number of jobs running at the same time. | 
**min_replica_count** | Option<**i32**> | KEDA ScaledJob `minReplicaCount`: jobs kept running even without pending events. The job's code must then wait for work instead of exiting, or KEDA restarts it at every poll. Must not exceed `max_replica_count`. Omitted or null leaves KEDA's default (0). | [optional]
**successful_jobs_history_limit** | Option<**i32**> | KEDA ScaledJob `successfulJobsHistoryLimit`: finished successful jobs kept. Omitted or null keeps 1, as for a cron job. | [optional]
**failed_jobs_history_limit** | Option<**i32**> | KEDA ScaledJob `failedJobsHistoryLimit`: failed jobs kept. Omitted or null keeps 1, as for a cron job. | [optional]
**scaling_strategy** | Option<[**models::KedaJobScalingStrategy**](KedaJobScalingStrategy.md)> |  | [optional]
**multiple_scalers_calculation** | Option<[**models::KedaMultipleScalersCalculation**](KedaMultipleScalersCalculation.md)> |  | [optional]
**scalers** | [**Vec<models::KedaScalerRequest>**](KedaScalerRequest.md) | The KEDA triggers of the job, with their trigger authentication. At least one must be enabled. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


