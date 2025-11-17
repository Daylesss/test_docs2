# ApiUndoClearTranscriptPostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meeting_id** | **str** | Meeting ID for transcript restoration | 

## Example

```python
from openapi_client.models.api_undo_clear_transcript_post_request import ApiUndoClearTranscriptPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiUndoClearTranscriptPostRequest from a JSON string
api_undo_clear_transcript_post_request_instance = ApiUndoClearTranscriptPostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiUndoClearTranscriptPostRequest.to_json())

# convert the object into a dict
api_undo_clear_transcript_post_request_dict = api_undo_clear_transcript_post_request_instance.to_dict()
# create an instance of ApiUndoClearTranscriptPostRequest from a dict
api_undo_clear_transcript_post_request_from_dict = ApiUndoClearTranscriptPostRequest.from_dict(api_undo_clear_transcript_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


