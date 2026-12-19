# \ServiceMainCallsApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_pod_access_credential**](ServiceMainCallsApi.md#create_pod_access_credential) | **POST** /service/{serviceId}/podAccessCredential | Create a pod access credential
[**create_service**](ServiceMainCallsApi.md#create_service) | **POST** /project/{projectId}/service | Create a service
[**create_service_deployment_restriction**](ServiceMainCallsApi.md#create_service_deployment_restriction) | **POST** /service/{serviceId}/deploymentRestriction | Create a service deployment restriction
[**delete_service**](ServiceMainCallsApi.md#delete_service) | **DELETE** /service/{serviceId} | Delete service
[**delete_service_deployment_restriction**](ServiceMainCallsApi.md#delete_service_deployment_restriction) | **DELETE** /service/{serviceId}/deploymentRestriction/{deploymentRestrictionId} | Delete a service deployment restriction
[**deploy_service**](ServiceMainCallsApi.md#deploy_service) | **POST** /service/{serviceId}/deploy | Deploy service
[**edit_service**](ServiceMainCallsApi.md#edit_service) | **PUT** /service/{serviceId} | Edit service
[**edit_service_deployment_restriction**](ServiceMainCallsApi.md#edit_service_deployment_restriction) | **PUT** /service/{serviceId}/deploymentRestriction/{deploymentRestrictionId} | Edit a service deployment restriction
[**get_service**](ServiceMainCallsApi.md#get_service) | **GET** /service/{serviceId} | Get service
[**get_service_git_webhook_status**](ServiceMainCallsApi.md#get_service_git_webhook_status) | **GET** /service/{serviceId}/gitWebhookStatus | Get git webhook status for a service
[**get_service_status**](ServiceMainCallsApi.md#get_service_status) | **GET** /service/{serviceId}/status | Get service status
[**list_project_services**](ServiceMainCallsApi.md#list_project_services) | **GET** /project/{projectId}/service | List project services
[**list_service_deployment_restrictions**](ServiceMainCallsApi.md#list_service_deployment_restrictions) | **GET** /service/{serviceId}/deploymentRestriction | List service deployment restrictions
[**redeploy_service**](ServiceMainCallsApi.md#redeploy_service) | **POST** /service/{serviceId}/redeploy | Redeploy service
[**stop_service**](ServiceMainCallsApi.md#stop_service) | **POST** /service/{serviceId}/stop | Stop service
[**sync_service_git_webhook**](ServiceMainCallsApi.md#sync_service_git_webhook) | **POST** /service/{serviceId}/gitWebhook/sync | Synchronize git webhook for a service
[**uninstall_service**](ServiceMainCallsApi.md#uninstall_service) | **POST** /service/{serviceId}/uninstall | Uninstall service



## create_pod_access_credential

> models::PodAccessCredentialResponse create_pod_access_credential(service_id, pod_access_credential_request)
Create a pod access credential

Returns a credential for one action, a shell or a port-forward, on one pod of an application or a container, valid until `expires_at` (at most 1 hour). The response also holds the cluster's Kubernetes API URL and CA, so the client connects to the pod through the cluster's API instead of the Qovery relay. `qovery shell --direct` and `qovery port-forward --direct` use it. Ask for a new credential for each connection; never reuse one.  Requires the shell right for `SHELL`, or the port-forward right for `PORT_FORWARD`, on the service's environment: the same check as the relay. Every credential issued and every permission denial (403) is written to the audit log before the answer. A 409 or a 429 grants nothing: it is counted and logged, not audited.  Works for applications and containers, on managed AWS EKS clusters, not catalog-managed, on Kubernetes 1.30 or later with the cluster advanced setting `k8s.api.pod_access.enabled`. Anything else answers 409 with a `reason`.  Limits of a credential: - it is pinned to the pod's name, not to one instance of the pod: a StatefulSet pod recreated under the same name stays reachable until `expires_at`; - right after the issue, the cluster can refuse a connection for up to 3 seconds, until every API server knows the credential's pod: retry within that time; - removing the caller's role in Qovery doesn't revoke a credential already issued; - a connection already open stays open after a role removal and after `expires_at`, until the client closes it or the pod stops: clients close it at `expires_at`.  Any answer other than 201, 401 or 403 means \"use the Qovery relay and print why\": a 409 with any `reason`, one the client doesn't know included, a 404, a 429 or a 500. On `agent_timeout` and `agent_error`, a client may first retry with backoff, then use the relay.  Returns 400 when `action` is missing or unknown, when `pod_name` is not a DNS-1123 subdomain of at most 253 characters, or when `container_name` is not a DNS-1123 label of at most 63 characters.  Policy api tokens: a policy that refuses requests by path must also cover `/service/{serviceId}/...`, or test the service kind in `input.qovery_metadata.service_type`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |
**pod_access_credential_request** | [**PodAccessCredentialRequest**](PodAccessCredentialRequest.md) |  | [required] |

### Return type

[**models::PodAccessCredentialResponse**](PodAccessCredentialResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_service

> models::BuildResponse create_service(project_id, body)
Create a service

Creates a service of the given `kind` in the project. Only `BUILD` is served for now. Applications, containers, jobs and the other kinds keep their own create routes, such as `POST /environment/{environmentId}/application`.  Requires MANAGER role on every environment type of the project, and ENV_CREATOR role on the cluster `cluster_id`.  A Build belongs to the project and to no environment. Its home cluster `cluster_id` is set here and never changes: Qovery pushes the Build's images to that cluster's registry. Its own variables have `variable_scope` `BUILD` and the Build's id as `variable_parent_id` (`POST /variable`); `APIVariableScopeEnum` says which variables are its build arguments.  The repository, its token, the branch, the Dockerfile and the build settings go through the same checks, with the same errors, as a container created from a Git repository with `POST /environment/{environmentId}/container`. Nothing is created when a check fails.  Returns 400 when: - `kind` is not `BUILD`; - `cluster_id` is not a cluster of the project's organization. An unknown cluster and a cluster of another organization get the same answer, before any role or setting of the cluster is checked; - `cluster_id` names a cluster with no build registry; - `cluster_id` names a cluster whose engine runs client side or is self-managed: a Build's home cluster needs an engine that Qovery runs. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **uuid::Uuid** | Project ID | [required] |
**body** | Option<**models::BuildRequest**> |  |  |

### Return type

[**models::BuildResponse**](BuildResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_service_deployment_restriction

> models::ServiceDeploymentRestrictionResponse create_service_deployment_restriction(service_id, service_deployment_restriction_request)
Create a service deployment restriction

Creates a deployment restriction on a service. Works for applications, jobs, Helm, Terraform and containers. Restrictions filter which pushes to the source branch deploy the service, by changed file path.  Returns 400 when the service cannot have restrictions: a job or container with an image source, a Helm or Terraform service not using a Git repository, or a kind without restrictions: a database or an agentic workflow. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |
**service_deployment_restriction_request** | Option<[**ServiceDeploymentRestrictionRequest**](ServiceDeploymentRestrictionRequest.md)> |  |  |

### Return type

[**models::ServiceDeploymentRestrictionResponse**](ServiceDeploymentRestrictionResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_service

> delete_service(service_id)
Delete service

Deletes a service from its id alone. Only Builds are served for now. Requires MANAGER role on every environment type of the service's project. Deleting a Build also deletes its variables, its Git repository link and its build settings. A Build that an application, a container or a job still uses can't be deleted.  Returns 400 when the service is of another kind: delete it with the route of its kind. The kind is checked after the caller's access: a service the caller can't access answers 403 or 404, whatever its kind. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_service_deployment_restriction

> delete_service_deployment_restriction(service_id, deployment_restriction_id)
Delete a service deployment restriction

Deletes a deployment restriction of a service. Works for applications, jobs, Helm, Terraform and containers.  Works on any container, whatever its source: a container's restrictions survive a switch to an image source, without effect until it switches back to a Git repository source.  Returns 400 when the service is a kind that cannot have deployment restrictions: a database or an agentic workflow. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |
**deployment_restriction_id** | **uuid::Uuid** | Deployment Restriction ID | [required] |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deploy_service

> models::Status deploy_service(service_id, force_event, deploy_request)
Deploy service

Deploys an application, a container or a job from its id alone. It starts the same deployment as the deploy route of the service's kind (`/application/{applicationId}/deploy`, `/container/{containerId}/deploy` or `/job/{jobId}/deploy`) and needs the same permission.  The body is the same for the three kinds. Send `git_commit_id` to deploy another commit of a service with a Git repository source, or `image_tag` to deploy another tag of a service with an image source. When not sent, the stored commit or tag is deployed. A field that does not match the service's source is handled as on the deploy route of the service's kind.  Returns 400 when the service is of another kind, such as a database, a Helm or a Terraform service, or when `forceEvent` is sent for a service that is not a job.  Policy api tokens: a policy that refuses requests by path must also cover `/service/{serviceId}/...`, or test the service kind in `input.qovery_metadata.service_type`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |
**force_event** | Option<[**JobForceEvent**](JobForceEvent.md)> | Jobs only: the event to deploy the job for. A job that does not have this event is not deployed. Sending it for an application or a container returns 400.  |  |
**deploy_request** | Option<[**DeployRequest**](DeployRequest.md)> |  |  |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_service

> models::BuildResponse edit_service(service_id, body)
Edit service

Edits a service from its id alone. Only Builds are served for now, and `kind` must be the service's kind. Requires MANAGER role on every environment type of the service's project.  On a Build, the body replaces the stored name and Git repository. The repository, its token, the branch, the Dockerfile and the build settings go through the same checks as on create. The home cluster `cluster_id` is read-only: the body has none, and a `cluster_id` sent anyway is ignored.  Returns 400 when the service is of another kind, or when `kind` is not the service's kind. The kind is checked after the caller's access: a service the caller can't access answers 403 or 404, whatever its kind. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |
**body** | Option<**models::BuildEditRequest**> |  |  |

### Return type

[**models::BuildResponse**](BuildResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## edit_service_deployment_restriction

> models::ServiceDeploymentRestrictionResponse edit_service_deployment_restriction(service_id, deployment_restriction_id, service_deployment_restriction_request)
Edit a service deployment restriction

Edits a deployment restriction of a service. Works for applications, jobs, Helm, Terraform and containers.  Returns 400 when the service is a container with an image source, or a kind that cannot have deployment restrictions: a database or an agentic workflow. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |
**deployment_restriction_id** | **uuid::Uuid** | Deployment Restriction ID | [required] |
**service_deployment_restriction_request** | Option<[**ServiceDeploymentRestrictionRequest**](ServiceDeploymentRestrictionRequest.md)> |  |  |

### Return type

[**models::ServiceDeploymentRestrictionResponse**](ServiceDeploymentRestrictionResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_service

> models::BuildResponse get_service(service_id)
Get service

Returns a service from its id alone, with its `kind`. Only Builds are served for now. Requires VIEWER role on the service's project.  Returns 400 when the service is of another kind, such as an application, a container or a job: get it with the route of its kind. The kind is checked after the caller's access: a service the caller can't access answers 403 or 404, whatever its kind. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::BuildResponse**](BuildResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_service_git_webhook_status

> models::GitWebhookStatusResponse get_service_git_webhook_status(service_id)
Get git webhook status for a service

Returns the webhook status for a git-based service. Checks if the Qovery webhook is correctly configured on the git provider (GitHub, GitLab, or Bitbucket).

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::GitWebhookStatusResponse**](GitWebhookStatusResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_service_status

> models::Status get_service_status(service_id)
Get service status

Returns the status of an application, a container or a job from its id alone. It answers as the status route of the service's kind (`/application/{applicationId}/status`, `/container/{containerId}/status` or `/job/{jobId}/status`) and needs the same permission.  Returns 400 when the service is of another kind, such as a database, a Helm or a Terraform service.  Policy api tokens: a policy that refuses requests by path must also cover `/service/{serviceId}/...`, or test the service kind in `input.qovery_metadata.service_type`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_project_services

> models::ServiceResponseList list_project_services(project_id, kind)
List project services

Lists the services of a project that the generic service routes serve, with their `kind`. Only Builds are served for now. Requires VIEWER role on the project.  Applications, containers, jobs and the other kinds are not listed here: list them per environment with `GET /environment/{environmentId}/services`, which never lists a Build. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**project_id** | **uuid::Uuid** | Project ID | [required] |
**kind** | Option<[**Vec<models::ServiceKindEnum>**](Models__ServiceKindEnum.md)> | Lists only the services of these kinds; repeat the parameter for several kinds. When not sent, every kind these routes serve is listed. A later API version can serve more kinds: send `kind` to list only the kinds your client knows.  |  |

### Return type

[**models::ServiceResponseList**](ServiceResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_service_deployment_restrictions

> models::ServiceDeploymentRestrictionResponseList list_service_deployment_restrictions(service_id)
List service deployment restrictions

Lists the deployment restrictions of a service. Works for applications, jobs, Helm, Terraform and containers. Restrictions filter which pushes to the source branch deploy the service, by changed file path.  Works on any container, whatever its source: a container's restrictions survive a switch to an image source, without effect until it switches back to a Git repository source.  Returns 400 when the service is a kind that cannot have deployment restrictions: a database or an agentic workflow. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::ServiceDeploymentRestrictionResponseList**](ServiceDeploymentRestrictionResponseList.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## redeploy_service

> models::Status redeploy_service(service_id)
Redeploy service

Redeploys an application, a container or a job from its id alone. It behaves as the redeploy route of the service's kind (`/application/{applicationId}/redeploy`, `/container/{containerId}/redeploy` or `/job/{jobId}/redeploy`) and needs the same permission.  Returns 400 when the service is of another kind, such as a database, a Helm or a Terraform service.  Policy api tokens: a policy that refuses requests by path must also cover `/service/{serviceId}/...`, or test the service kind in `input.qovery_metadata.service_type`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## stop_service

> models::Status stop_service(service_id)
Stop service

Stops an application, a container or a job from its id alone. It behaves as the stop route of the service's kind (`/application/{applicationId}/stop`, `/container/{containerId}/stop` or `/job/{jobId}/stop`) and needs the same permission.  Returns 400 when the service is of another kind, such as a database, a Helm or a Terraform service.  Policy api tokens: a policy that refuses requests by path must also cover `/service/{serviceId}/...`, or test the service kind in `input.qovery_metadata.service_type`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## sync_service_git_webhook

> models::GitWebhookStatusResponse sync_service_git_webhook(service_id)
Synchronize git webhook for a service

Synchronizes the Qovery webhook configuration for a git-based service. - If no webhook exists, creates one with the correct configuration - If webhook exists but is misconfigured, updates it with the correct events - If webhook is already correctly configured, returns current status Works with GitHub, GitLab, and Bitbucket repositories. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::GitWebhookStatusResponse**](GitWebhookStatusResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## uninstall_service

> models::Status uninstall_service(service_id)
Uninstall service

Deletes the resources of an application, a container or a job but keeps its Qovery configuration, from its id alone. It behaves as the uninstall route of the service's kind (`/application/{applicationId}/uninstall`, `/container/{containerId}/uninstall` or `/job/{jobId}/uninstall`) and needs the same permission.  Returns 400 when the service is of another kind, such as a database, a Helm or a Terraform service.  Policy api tokens: a policy that refuses requests by path must also cover `/service/{serviceId}/...`, or test the service kind in `input.qovery_metadata.service_type`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**service_id** | **uuid::Uuid** | Service ID of an application/job/container/database | [required] |

### Return type

[**models::Status**](Status.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

