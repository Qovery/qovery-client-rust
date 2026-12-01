# MemberRoleUpdateRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **String** | specify the git provider user id | 
**role_id** | Option<**uuid::Uuid**> | Deprecated, use `role_ids`. Gives the member this single role, as `role_ids` does with one item. Send exactly one of `role_id` and `role_ids`. | [optional]
**role_ids** | Option<**HashSet<uuid::Uuid>**> | The roles the member holds in the organization from now on. They replace every role the member had. Send exactly one of `role_id` and `role_ids`: sending both or none is a 400. Between 1 and 10 roles, each at most once, an unknown role is a 404. The organization owner cannot be given roles: that is a 400. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


