# ContainerSourceResponse

## Enum Variants

| Name | Description |
|---- | -----|
| ContainerSourceResponseOneOf | Where the image of a container or an application comes from: - &#x60;image&#x60;: an image from a container registry; - &#x60;git_repository&#x60;: a Git repository with a Dockerfile, that Qovery builds; - &#x60;build&#x60;: the image that a Build produces. It comes with &#x60;image&#x60;, which holds the image last deployed from the Build (see &#x60;BuildSource&#x60;), so a client that doesn&#39;t know &#x60;build&#x60; reads the service as running that image.  Only the key of the current source is returned, plus &#x60;image&#x60; beside &#x60;build&#x60;. The other keys are omitted, never sent as &#x60;null&#x60;.  Always returned by API servers that support sources for that kind of service; absent on older servers.  |
| ContainerSourceResponseOneOf1 | Where the image of a container or an application comes from: - &#x60;image&#x60;: an image from a container registry; - &#x60;git_repository&#x60;: a Git repository with a Dockerfile, that Qovery builds; - &#x60;build&#x60;: the image that a Build produces. It comes with &#x60;image&#x60;, which holds the image last deployed from the Build (see &#x60;BuildSource&#x60;), so a client that doesn&#39;t know &#x60;build&#x60; reads the service as running that image.  Only the key of the current source is returned, plus &#x60;image&#x60; beside &#x60;build&#x60;. The other keys are omitted, never sent as &#x60;null&#x60;.  Always returned by API servers that support sources for that kind of service; absent on older servers.  |

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


