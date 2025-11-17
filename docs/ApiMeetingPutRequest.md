# ApiMeetingPutRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meeting_id** | **str** | Meeting ID to update | 
**new_name** | **str** | New meeting title | 

## Example

```python
from openapi_client.models.api_meeting_put_request import ApiMeetingPutRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiMeetingPutRequest from a JSON string
api_meeting_put_request_instance = ApiMeetingPutRequest.from_json(json)
# print the JSON string representation of the object
print(ApiMeetingPutRequest.to_json())

# convert the object into a dict
api_meeting_put_request_dict = api_meeting_put_request_instance.to_dict()
# create an instance of ApiMeetingPutRequest from a dict
api_meeting_put_request_from_dict = ApiMeetingPutRequest.from_dict(api_meeting_put_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


