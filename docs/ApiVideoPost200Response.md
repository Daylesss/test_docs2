# ApiVideoPost200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meeting_id** | **str** | ID of the meeting | [optional] 
**user_id** | **str** | ID of the user who uploaded the file | [optional] 

## Example

```python
from openapi_client.models.api_video_post200_response import ApiVideoPost200Response

# TODO update the JSON string below
json = "{}"
# create an instance of ApiVideoPost200Response from a JSON string
api_video_post200_response_instance = ApiVideoPost200Response.from_json(json)
# print the JSON string representation of the object
print(ApiVideoPost200Response.to_json())

# convert the object into a dict
api_video_post200_response_dict = api_video_post200_response_instance.to_dict()
# create an instance of ApiVideoPost200Response from a dict
api_video_post200_response_from_dict = ApiVideoPost200Response.from_dict(api_video_post200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


