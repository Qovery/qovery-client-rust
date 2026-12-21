# BlueprintStageSourceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stage** | **String** | The stage name in the stack's manifest. | 
**build** | [**models::BuildSource**](BuildSource.md) | The Build whose image the stage publishes, and the tag it follows. - `BuildSource`'s rules apply as for an application: the Build is in the environment's project and the environment is on the Build's home cluster. The caller needs read access to the Build: an unknown Build, a Build of another project and a Build the caller can't read get the same 400. - `tag` must be `latest`: the stage publishes the image its Build produces in the same deployment. A pinned tag returns 400, naming the stage and the tag. - A stack can't be created in a production environment, which refuses `latest`: that returns 400. An environment that holds a stack can't be made a production environment either. - A Build that uses the service catalog's Git token returns 400. - The stage publishes one folder of the Build's image into the stack's bucket. The folder is a stack input in `variables`: an absolute path in the image, never `/`, with no `..`. - The Build gets nothing from the stack: no stack output and no cloud credentials. - Nothing here holds a token, a value or a variable: the Git settings and build variables are set on the Build through the Build API.  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


