# ApiGenerateNewTemplatePostRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**meeting_id** | **str** | Meeting ID for which to generate new template | 
**template_name** | [**Templates**](Templates.md) |  | 

## Example

```python
from openapi_client.models.api_generate_new_template_post_request import ApiGenerateNewTemplatePostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ApiGenerateNewTemplatePostRequest from a JSON string
api_generate_new_template_post_request_instance = ApiGenerateNewTemplatePostRequest.from_json(json)
# print the JSON string representation of the object
print(ApiGenerateNewTemplatePostRequest.to_json())

# convert the object into a dict
api_generate_new_template_post_request_dict = api_generate_new_template_post_request_instance.to_dict()
# create an instance of ApiGenerateNewTemplatePostRequest from a dict
api_generate_new_template_post_request_from_dict = ApiGenerateNewTemplatePostRequest.from_dict(api_generate_new_template_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


