# \AgenticWorkflowsApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_agentic_workflow_deployment**](AgenticWorkflowsApi.md#cancel_agentic_workflow_deployment) | **POST** /agenticWorkflow/{agenticWorkflowId}/cancelDeployment | Cancel agentic workflow deployment
[**create_agentic_workflow**](AgenticWorkflowsApi.md#create_agentic_workflow) | **POST** /environment/{environmentId}/agenticWorkflow | Create an agentic workflow
[**delete_agentic_workflow**](AgenticWorkflowsApi.md#delete_agentic_workflow) | **DELETE** /agenticWorkflow/{agenticWorkflowId} | Delete an agentic workflow
[**deploy_agentic_workflow**](AgenticWorkflowsApi.md#deploy_agentic_workflow) | **POST** /agenticWorkflow/{agenticWorkflowId}/deploy | Deploy an agentic workflow
[**edit_agentic_workflow**](AgenticWorkflowsApi.md#edit_agentic_workflow) | **PUT** /agenticWorkflow/{agenticWorkflowId} | Edit an agentic workflow
[**get_agentic_workflow**](AgenticWorkflowsApi.md#get_agentic_workflow) | **GET** /agenticWorkflow/{agenticWorkflowId} | Get an agentic workflow
[**list_agentic_workflow_deployment_history_v2**](AgenticWorkflowsApi.md#list_agentic_workflow_deployment_history_v2) | **GET** /agenticWorkflow/{agenticWorkflowId}/deploymentHistoryV2 | List agentic workflow deployments
[**list_agentic_workflow_run_history**](AgenticWorkflowsApi.md#list_agentic_workflow_run_history) | **GET** /agenticWorkflow/{agenticWorkflowId}/runHistory | List agentic workflow runs
[**list_agentic_workflows**](AgenticWorkflowsApi.md#list_agentic_workflows) | **GET** /environment/{environmentId}/agenticWorkflow | List agentic workflows



## cancel_agentic_workflow_deployment

> cancel_agentic_workflow_deployment(agentic_workflow_id, cancel_agentic_workflow_deployment_request)
Cancel agentic workflow deployment

Cancel the deployment currently running the agentic workflow. An agentic workflow only ever runs as part of a deployment of its environment, so this cancels that environment deployment and aborts the workflow's running job.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |
**cancel_agentic_workflow_deployment_request** | Option<[**CancelAgenticWorkflowDeploymentRequest**](CancelAgenticWorkflowDeploymentRequest.md)> |  |  |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_agentic_workflow

> models::AgenticWorkflowResponse create_agentic_workflow(environment_id, agentic_workflow_request)
Create an agentic workflow

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |
**agentic_workflow_request** | Option<[**AgenticWorkflowRequest**](AgenticWorkflowRequest.md)> |  |  |

### Return type

[**models::AgenticWorkflowResponse**](AgenticWorkflowResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_agentic_workflow

> models::Status delete_agentic_workflow(agentic_workflow_id)
Delete an agentic workflow

Delete an agentic workflow. This queues a deployment that removes the workflow's Kubernetes resources, and the workflow is deleted once that deployment completes. A workflow that was never deployed is removed immediately, with no deployment.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deploy_agentic_workflow

> models::Status deploy_agentic_workflow(agentic_workflow_id)
Deploy an agentic workflow

Deploy the agentic workflow service so its configuration can be tested. Routine runs of the workflow are triggered by its webhook or its schedule, not by this endpoint. Each deploy is recorded in the run history as a MANUAL run before it is queued: if the run cannot be recorded, the deploy is not queued and the call fails with a 500 that is safe to retry.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_agentic_workflow

> models::AgenticWorkflowResponse edit_agentic_workflow(agentic_workflow_id, agentic_workflow_request)
Edit an agentic workflow

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |
**agentic_workflow_request** | Option<[**AgenticWorkflowRequest**](AgenticWorkflowRequest.md)> |  |  |

### Return type

[**models::AgenticWorkflowResponse**](AgenticWorkflowResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_agentic_workflow

> models::AgenticWorkflowResponse get_agentic_workflow(agentic_workflow_id)
Get an agentic workflow

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |

### Return type

[**models::AgenticWorkflowResponse**](AgenticWorkflowResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agentic_workflow_deployment_history_v2

> models::DeploymentHistoryServicePaginatedResponseListV2 list_agentic_workflow_deployment_history_v2(agentic_workflow_id, page_size)
List agentic workflow deployments

Returns the 20 last agentic workflow deployments

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |
**page_size** | Option<**f64**> | The number of deployments to return in the current page |  |[default to 20]

### Return type

[**models::DeploymentHistoryServicePaginatedResponseListV2**](DeploymentHistoryServicePaginatedResponseListV2.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agentic_workflow_run_history

> models::AgenticWorkflowRunPaginatedResponseList list_agentic_workflow_run_history(agentic_workflow_id, page, page_size)
List agentic workflow runs

Returns the runs recorded for this agentic workflow, newest first: sorted by created_at descending, then by id descending. Runs are added as they are triggered, so a run added between two requests shifts the runs after it towards later pages. agenticWorkflowId is matched against source_workflow_id, the workflow a run was requested for. A CLONE_ENVIRONMENT run is listed under that workflow, not under the clone that executed it. There is no lineage resolution either, so a clone's own ID returns no runs at all. Only runs that were launched appear here. A trigger that failed before launching, such as one turned away by the rate limiter, leaves no run. Runs that predate this endpoint are not backfilled.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**agentic_workflow_id** | **uuid::Uuid** |  | [required] |
**page** | Option<**i32**> | Page number, starting at 1. Increment this value to retrieve subsequent pages of run history, keeping pageSize unchanged. |  |[default to 1]
**page_size** | Option<**i32**> | The number of runs to return in the current page. Must be between 1 and 100. |  |[default to 20]

### Return type

[**models::AgenticWorkflowRunPaginatedResponseList**](AgenticWorkflowRunPaginatedResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_agentic_workflows

> models::AgenticWorkflowResponseList list_agentic_workflows(environment_id)
List agentic workflows

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |

### Return type

[**models::AgenticWorkflowResponseList**](AgenticWorkflowResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

