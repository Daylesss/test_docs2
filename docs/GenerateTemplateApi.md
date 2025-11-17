# openapi_client.GenerateTemplateApi

All URIs are relative to *https://backend.mymeet.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_generate_new_template_post**](GenerateTemplateApi.md#api_generate_new_template_post) | **POST** /api/generate-new-template | Generate new template for existing meeting


# **api_generate_new_template_post**
> ApiGenerateNewTemplatePost200Response api_generate_new_template_post(api_key, api_generate_new_template_post_request)

Generate new template for existing meeting

Generate new template type for already processed meeting

### Example


```python
import openapi_client
from openapi_client.models.api_generate_new_template_post200_response import ApiGenerateNewTemplatePost200Response
from openapi_client.models.api_generate_new_template_post_request import ApiGenerateNewTemplatePostRequest
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://backend.mymeet.ai
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://backend.mymeet.ai"
)


# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.GenerateTemplateApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    api_generate_new_template_post_request = openapi_client.ApiGenerateNewTemplatePostRequest() # ApiGenerateNewTemplatePostRequest | 

    try:
        # Generate new template for existing meeting
        api_response = api_instance.api_generate_new_template_post(api_key, api_generate_new_template_post_request)
        print("The response of GenerateTemplateApi->api_generate_new_template_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GenerateTemplateApi->api_generate_new_template_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **api_generate_new_template_post_request** | [**ApiGenerateNewTemplatePostRequest**](ApiGenerateNewTemplatePostRequest.md)|  | 

### Return type

[**ApiGenerateNewTemplatePost200Response**](ApiGenerateNewTemplatePost200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successfully started template generation |  -  |
**400** | Bad request - missing required parameters |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

