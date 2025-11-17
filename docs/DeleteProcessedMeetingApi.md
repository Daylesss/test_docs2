# openapi_client.DeleteProcessedMeetingApi

All URIs are relative to *https://backend.mymeet.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_video_report_delete**](DeleteProcessedMeetingApi.md#api_video_report_delete) | **DELETE** /api/video/report | delete meeting


# **api_video_report_delete**
> api_video_report_delete(api_key, meeting_id)

delete meeting

See sample code [here](https://github.com/MyMeetAI/API-Docs/tree/main?tab=readme-ov-file#get-meeting-json).

### Example


```python
import openapi_client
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
    api_instance = openapi_client.DeleteProcessedMeetingApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    meeting_id = 'meeting_id_example' # str | Meeting ID

    try:
        # delete meeting
        api_instance.api_video_report_delete(api_key, meeting_id)
    except Exception as e:
        print("Exception when calling DeleteProcessedMeetingApi->api_video_report_delete: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **meeting_id** | **str**| Meeting ID | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | meeting deleted successfully |  -  |
**401** | Unauthorized |  -  |
**400** | Invalid meeting_id |  -  |
**403** | meeting is unavailable due to permissions |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

