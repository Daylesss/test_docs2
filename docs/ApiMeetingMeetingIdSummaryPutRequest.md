# ApiMeetingMeetingIdSummaryPutRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template_name** | [**Templates**](Templates.md) |  | 
**entity_name** | [**Entities**](Entities.md) |  | 
**new_summary_text** | **str** | New summary text | 

## Example

```python
from openapi_client.models.api_meeting_meeting_id_summary_put_request import ApiMeetingMeetingIdSummaryPutRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiMeetingMeetingIdSummaryPutRequest from a JSON string
api_meeting_meeting_id_summary_put_request_instance = ApiMeetingMeetingIdSummaryPutRequest.from_json(json)
# print the JSON string representation of the object
print(ApiMeetingMeetingIdSummaryPutRequest.to_json())

# convert the object into a dict
api_meeting_meeting_id_summary_put_request_dict = api_meeting_meeting_id_summary_put_request_instance.to_dict()
# create an instance of ApiMeetingMeetingIdSummaryPutRequest from a dict
api_meeting_meeting_id_summary_put_request_from_dict = ApiMeetingMeetingIdSummaryPutRequest.from_dict(api_meeting_meeting_id_summary_put_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


