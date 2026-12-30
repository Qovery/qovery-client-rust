# \GitRepositoriesApi

All URIs are relative to *https://api.qovery.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**detect_build_settings_from_git_repository**](GitRepositoriesApi.md#detect_build_settings_from_git_repository) | **POST** /organization/{organizationId}/detectBuildSettingsFromGitRepository | Detect build settings from a Git repository
[**list_directories_from_git_repository**](GitRepositoriesApi.md#list_directories_from_git_repository) | **POST** /organization/{organizationId}/listDirectoriesFromGitRepository | List directories from a git repository



## detect_build_settings_from_git_repository

> models::GitRepositoryBuildSettingsResponse detect_build_settings_from_git_repository(organization_id, git_repository_build_settings_request)
Detect build settings from a Git repository

Read the repository's `package.json` and Dockerfile with the organization's Git connection and return the settings derived from them: the build preset that builds the application, the UI framework it is written with, and the folder of the final image that holds the static files. A setting that isn't detected has a `status` that says why. `package.json` is read next to the Dockerfile, else in `root_path`. The build preset and the framework both come from that one `package.json`. The response holds only derived settings, never file contents. Nothing is saved.  A 400 means that the input is invalid, or that the host of `url` isn't the Git connection's. A 404 means that the organization or the Git token doesn't exist. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**git_repository_build_settings_request** | [**GitRepositoryBuildSettingsRequest**](GitRepositoryBuildSettingsRequest.md) |  | [required] |

### Return type

[**models::GitRepositoryBuildSettingsResponse**](GitRepositoryBuildSettingsResponse.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## list_directories_from_git_repository

> models::ListDirectoriesFromGitRepository200Response list_directories_from_git_repository(organization_id, application_git_repository_request)
List directories from a git repository

List immediate subdirectories at a specified path in a git repository. This endpoint is used when creating Terraform services to help users browse and select the appropriate root path. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**organization_id** | **uuid::Uuid** | Organization ID | [required] |
**application_git_repository_request** | Option<[**ApplicationGitRepositoryRequest**](ApplicationGitRepositoryRequest.md)> |  |  |

### Return type

[**models::ListDirectoriesFromGitRepository200Response**](listDirectoriesFromGitRepository_200_response.md)

### Authorization

[ApiKeyAuth](../README.md#ApiKeyAuth), [bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

