# openapi_client.RecordMeetingApi

All URIs are relative to *https://backend.mymeet.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_record_meeting_post**](RecordMeetingApi.md#api_record_meeting_post) | **POST** /api/record-meeting | Add bot for meeting


# **api_record_meeting_post**
> api_record_meeting_post(recording)

Add bot for meeting

Record online meeting Google Meet, Zoom, Yandex.Telemost, SberJazz. See sample code [here](https://github.com/MyMeetAI/API-Docs/tree/main?tab=readme-ov-file#record-online-meeting).

### Example


```python
import openapi_client
from openapi_client.models.recording import Recording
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
    api_instance = openapi_client.RecordMeetingApi(api_client)
    recording = openapi_client.Recording() # Recording | 

    try:
        # Add bot for meeting
        api_instance.api_record_meeting_post(recording)
    except Exception as e:
        print("Exception when calling RecordMeetingApi->api_record_meeting_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **recording** | [**Recording**](Recording.md)|  | 

### Return type

void (empty response body)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Unauthorized |  -  |
**402** | Your limit is over |  -  |
**409** | Meeting already scheduled |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

