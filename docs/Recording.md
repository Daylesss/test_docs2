# Recording


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | **str** | Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
**link** | **str** | Meeting url | 
**meeting_password** | **str** | Meeting password (optional) | [optional] 
**cron** | **str** | UTC DateTime of meeting in cron format. See this [link](https://docs.oracle.com/cd/E12058_01/doc/doc.1014/e12030/cron_expressions.htm). Leave it empty to post NOW request | [optional] 
**participants** | **str** | list of emails to send followup | [optional] 
**local_date_time** | **datetime** | Local DateTime of meeting | 
**title** | **str** | Any title of your meeting. It will be the name of report | 
**source** | **str** |  | 
**template_name** | [**Templates**](Templates.md) |  | 

## Example

```python
from openapi_client.models.recording import Recording

# TODO update the JSON string below
json = "{}"
# create an instance of Recording from a JSON string
recording_instance = Recording.from_json(json)
# print the JSON string representation of the object
print(Recording.to_json())

# convert the object into a dict
recording_dict = recording_instance.to_dict()
# create an instance of Recording from a dict
recording_from_dict = Recording.from_dict(recording_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


