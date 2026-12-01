# Member

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**created_at** | **String** |  | [readonly]
**updated_at** | Option<**String**> |  | [optional][readonly]
**name** | Option<**String**> |  | [optional]
**nickname** | Option<**String**> |  | [optional]
**email** | **String** |  | 
**profile_picture_url** | Option<**String**> |  | [optional]
**last_activity_at** | Option<**String**> | last time the user was connected | [optional]
**role** | Option<[**models::InviteMemberRoleEnum**](InviteMemberRoleEnum.md)> |  | [optional]
**role_name** | Option<**String**> | the role linked to the user. It is the name of the first of `roles`, kept for clients that know a single role per member | [optional]
**role_id** | Option<**uuid::Uuid**> | the id of the role linked to the user. It is the id of the first of `roles`, kept for clients that know a single role per member | [optional]
**roles** | Option<[**Vec<models::MemberRole>**](MemberRole.md)> | Every role of the member in the organization, the first one first. The organization owner is listed with the owner role alone. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


