# \BlueprintMainCallsApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**check_blueprint_update**](BlueprintMainCallsApi.md#check_blueprint_update) | **GET** /blueprint/{blueprintId}/update | Check if a blueprint service has an available update
[**create_blueprint**](BlueprintMainCallsApi.md#create_blueprint) | **POST** /environment/{environmentId}/blueprint | Create a blueprint service in an environment
[**create_blueprint_deployment**](BlueprintMainCallsApi.md#create_blueprint_deployment) | **POST** /environment/{environmentId}/blueprintDeployment | Create a blueprint service and report the dispatch it started
[**delete_blueprint**](BlueprintMainCallsApi.md#delete_blueprint) | **DELETE** /blueprint/{blueprintId} | Delete a blueprint and the services it created
[**deploy_blueprint**](BlueprintMainCallsApi.md#deploy_blueprint) | **POST** /blueprint/{blueprintId}/deploy | Deploy (apply) the current blueprint spec
[**get_blueprint**](BlueprintMainCallsApi.md#get_blueprint) | **GET** /blueprint/{blueprintId} | Get a blueprint service and the status of its latest dispatch
[**get_blueprint_catalog**](BlueprintMainCallsApi.md#get_blueprint_catalog) | **GET** /organization/{organizationId}/blueprint/catalog | Get the blueprint service catalog
[**get_blueprint_database**](BlueprintMainCallsApi.md#get_blueprint_database) | **GET** /blueprint/{blueprintId}/database | Get the database a blueprint manages
[**get_blueprint_database_master_credentials**](BlueprintMainCallsApi.md#get_blueprint_database_master_credentials) | **GET** /blueprint/{blueprintId}/database/masterCredentials | Get master credentials of a blueprint database
[**get_blueprint_variables**](BlueprintMainCallsApi.md#get_blueprint_variables) | **GET** /blueprint/{blueprintId}/variables | Get persisted blueprint variables
[**list_blueprint_stacks**](BlueprintMainCallsApi.md#list_blueprint_stacks) | **GET** /environment/{environmentId}/blueprintStack | List the blueprint stacks of an environment
[**preview_blueprint_update**](BlueprintMainCallsApi.md#preview_blueprint_update) | **POST** /blueprint/{blueprintId}/update/preview | Preview a blueprint update
[**update_blueprint**](BlueprintMainCallsApi.md#update_blueprint) | **PATCH** /blueprint/{blueprintId} | Update a blueprint service



## check_blueprint_update

> models::BlueprintUpdateResponse check_blueprint_update(blueprint_id)
Check if a blueprint service has an available update

Returns the update availability for a deployed blueprint service, including the latest tag, and a diff of variables that are new, changed, or removed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

[**models::BlueprintUpdateResponse**](BlueprintUpdateResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_blueprint

> models::BlueprintResponse create_blueprint(environment_id, blueprint_create_request, deploy)
Create a blueprint service in an environment

Instantiates a blueprint from the service catalog into the given environment. Pass `deploy=true` to trigger an immediate deployment after creation. The tag can name a stack: see `kind` in `BlueprintCreateRequest`. For a stack, the dispatch creates its members, and `deploy=true` then deploys its stages in one deployment. With `deploy=false` the stack deployment ends once the members exist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |
**blueprint_create_request** | [**BlueprintCreateRequest**](BlueprintCreateRequest.md) |  | [required] |
**deploy** | Option<**bool**> | Trigger a deployment immediately after creation |  |[default to false]

### Return type

[**models::BlueprintResponse**](BlueprintResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## create_blueprint_deployment

> models::BlueprintCreationResponse create_blueprint_deployment(environment_id, blueprint_create_request, deploy)
Create a blueprint service and report the dispatch it started

Instantiates a blueprint from the service catalog into the given environment and returns the ids of the engine dispatch it started. Pass `deploy=true` to trigger an immediate deployment after creation. Takes the same request as POST /environment/{environmentId}/blueprint. That endpoint answers 201, which claims a service that does not exist yet: the dispatch creating the underlying Helm/Terraform service runs on a background executor after the transaction commits. This one always answers 202 and hands back `deployment_id` and `execution_id`, which GET /blueprint/{blueprintId} resolves. The tag can name a stack: see `kind` in `BlueprintCreateRequest`. For a stack, the dispatch creates its members, and `deploy=true` then deploys its stages in one deployment. With `deploy=false` the stack deployment ends once the members exist.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |
**blueprint_create_request** | [**BlueprintCreateRequest**](BlueprintCreateRequest.md) |  | [required] |
**deploy** | Option<**bool**> | Trigger a deployment immediately after creation |  |[default to false]

### Return type

[**models::BlueprintCreationResponse**](BlueprintCreationResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## delete_blueprint

> delete_blueprint(blueprint_id)
Delete a blueprint and the services it created

Deletes a blueprint and the services it created. - A `ServiceBlueprint`: deletes its Helm or Terraform service, as the service's own delete does. The blueprint goes once the engine has deleted the service, or at once when it has no service (a failed dispatch). - A stack: one deletion over its members, in reverse stage order. Each stage is deleted only once every later stage is gone. A failed step stops the deletion and keeps every member not yet deleted: `latest_deployment` then shows `phase` `DELETING`, `status` `FAILED` and `failed_member`, and calling this again retries. - A stack whose members are being created or whose stages are being deployed returns 409: call this again once that deployment ends. - A `ServiceBlueprint` whose service is still being created returns 409: call this again once that dispatch ends. A creation older than 45 minutes no longer blocks the delete. - Allowed even when stacks are not enabled for the organization. On the blueprint of a stack member it returns 400, naming the stack. - Needs the same permission as deleting the services the blueprint created.  A call while the deletion runs returns 202 again, so the call can be retried safely. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

 (empty response body)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## deploy_blueprint

> models::BlueprintDeploymentAckResponse deploy_blueprint(blueprint_id)
Deploy (apply) the current blueprint spec

Deploys the blueprint's currently saved settings to its service. Call this after saving changes with PATCH /blueprint/{blueprintId} (and, optionally, previewing them) to roll them out. No request body: it deploys whatever is currently saved on the blueprint. On a stack it redeploys every stage, in order. On a member of a stack, it returns 400, naming the stack.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

[**models::BlueprintDeploymentAckResponse**](BlueprintDeploymentAckResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_blueprint

> models::BlueprintDetailsResponse get_blueprint(blueprint_id)
Get a blueprint service and the status of its latest dispatch

Returns the blueprint, the Helm/Terraform service its dispatch produced once that service exists, and the latest dispatch with its status and the engine's error message. This is the only way to learn that a dispatch failed. Success is pushed over the `/blueprint/service-created` websocket, but there is no failure counterpart, so a client that only listens on the websocket waits forever on a dispatch that errored.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

[**models::BlueprintDetailsResponse**](BlueprintDetailsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_blueprint_catalog

> models::BlueprintCatalogResponse get_blueprint_catalog(organization_id)
Get the blueprint service catalog

Retrieves the Qovery service catalog from the public GitHub repository (Qovery/service-catalog). The catalog lists all available blueprints that can be deployed.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |

### Return type

[**models::BlueprintCatalogResponse**](BlueprintCatalogResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_blueprint_database

> models::BlueprintDatabaseResponse get_blueprint_database(blueprint_id)
Get the database a blueprint manages

Returns the kind of database a blueprint manages and its endpoint, read from the `DB_ADDRESS` and `DB_PORT` outputs of its terraform service. `endpoint` is null until a deploy has reported it. Port-forward dials this endpoint to reach a blueprint database.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

[**models::BlueprintDatabaseResponse**](BlueprintDatabaseResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_blueprint_database_master_credentials

> models::Credentials get_blueprint_database_master_credentials(blueprint_id)
Get master credentials of a blueprint database

Returns the host, port, login and password of the database a blueprint manages, read from the outputs of its terraform service. Requires the same permission as a managed database's master credentials.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

[**models::Credentials**](Credentials.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_blueprint_variables

> Vec<models::BlueprintConfigurationVariable> get_blueprint_variables(blueprint_id)
Get persisted blueprint variables

Returns the persisted variables for a blueprint. Secret variables are identified by `is_secret` and never include their value.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |

### Return type

[**Vec<models::BlueprintConfigurationVariable>**](BlueprintConfigurationVariable.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_blueprint_stacks

> models::BlueprintStackListResponse list_blueprint_stacks(environment_id)
List the blueprint stacks of an environment

Lists the stacks of this environment only, in creation order: each with its members, its latest deployment and, for a stack that publishes a site, the site's address and the Git source it is built from. `results` is empty when the environment has no stack. Stacks are listed even in an organization where they aren't enabled. The list holds no variable, input, wiring or error text, and no output but the site's `url`. Read why a deployment failed with GET /blueprint/{blueprintId}.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**environment_id** | **uuid::Uuid** | Environment ID | [required] |

### Return type

[**models::BlueprintStackListResponse**](BlueprintStackListResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## preview_blueprint_update

> models::BlueprintUpdatePreviewResponse preview_blueprint_update(blueprint_id, blueprint_update_request)
Preview a blueprint update

Dry-runs a blueprint update without persisting any changes. Returns a preview ID and the resolved service type. Both `variables` and `spec_overrides` follow RFC 7396 patch semantics. On a stack, or on a member of a stack, it returns 400.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |
**blueprint_update_request** | [**BlueprintUpdateRequest**](BlueprintUpdateRequest.md) |  | [required] |

### Return type

[**models::BlueprintUpdatePreviewResponse**](BlueprintUpdatePreviewResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## update_blueprint

> models::BlueprintResponse update_blueprint(blueprint_id, blueprint_update_request)
Update a blueprint service

Persists new values for a deployed blueprint service. Intended to be called after reviewing the diff returned by GET /blueprint/{blueprintId}/update. `variables` and `spec_overrides` follow JSON Merge Patch (RFC 7396) semantics: non-null value on a key upserts it, null value removes it, absent keys are left untouched, and passing null for the whole field leaves all existing values unchanged. **Note:** `name`, `tag`, and `icon` are required on every call. On a stack, or on a member of a stack, it returns 400.

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**blueprint_id** | **uuid::Uuid** | Blueprint ID | [required] |
**blueprint_update_request** | [**BlueprintUpdateRequest**](BlueprintUpdateRequest.md) |  | [required] |

### Return type

[**models::BlueprintResponse**](BlueprintResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

