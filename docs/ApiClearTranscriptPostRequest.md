# ApiClearTranscriptPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meeting_id** | **str** | Meeting ID for which to clear transcript | 

## Example

```python
from openapi_client.models.api_clear_transcript_post_request import ApiClearTranscriptPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiClearTranscriptPostRequest from a JSON string
api_clear_transcript_post_request_instance = ApiClearTranscriptPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiClearTranscriptPostRequest.to_json())

# convert the object into a dict
api_clear_transcript_post_request_dict = api_clear_transcript_post_request_instance.to_dict()
# create an instance of ApiClearTranscriptPostRequest from a dict
api_clear_transcript_post_request_from_dict = ApiClearTranscriptPostRequest.from_dict(api_clear_transcript_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


