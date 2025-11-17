# openapi_client.MeetingManagementApi

All URIs are relative to *https://backend.mymeet.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_clear_transcript_post**](MeetingManagementApi.md#api_clear_transcript_post) | **POST** /api/clear-transcript | Clear meeting transcript
[**api_meeting_meeting_id_summary_put**](MeetingManagementApi.md#api_meeting_meeting_id_summary_put) | **PUT** /api/meeting/{meetingId}/summary | Update meeting summary part
[**api_meeting_put**](MeetingManagementApi.md#api_meeting_put) | **PUT** /api/meeting | Rename meeting
[**api_undo_clear_transcript_post**](MeetingManagementApi.md#api_undo_clear_transcript_post) | **POST** /api/undo-clear-transcript | Restore cleared transcript


# **api_clear_transcript_post**
> api_clear_transcript_post(api_key, api_clear_transcript_post_request)

Clear meeting transcript

Clear transcript for specific meeting

### Example


```python
import openapi_client
from openapi_client.models.api_clear_transcript_post_request import ApiClearTranscriptPostRequest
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
    api_instance = openapi_client.MeetingManagementApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    api_clear_transcript_post_request = openapi_client.ApiClearTranscriptPostRequest() # ApiClearTranscriptPostRequest | 

    try:
        # Clear meeting transcript
        api_instance.api_clear_transcript_post(api_key, api_clear_transcript_post_request)
    except Exception as e:
        print("Exception when calling MeetingManagementApi->api_clear_transcript_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **api_clear_transcript_post_request** | [**ApiClearTranscriptPostRequest**](ApiClearTranscriptPostRequest.md)|  | 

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
**200** | Successfully started transcript clearing |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_meeting_meeting_id_summary_put**
> api_meeting_meeting_id_summary_put(api_key, meeting_id, api_meeting_meeting_id_summary_put_request)

Update meeting summary part

Update specific part of meeting summary

### Example


```python
import openapi_client
from openapi_client.models.api_meeting_meeting_id_summary_put_request import ApiMeetingMeetingIdSummaryPutRequest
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
    api_instance = openapi_client.MeetingManagementApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    meeting_id = 'meeting_id_example' # str | Meeting ID
    api_meeting_meeting_id_summary_put_request = openapi_client.ApiMeetingMeetingIdSummaryPutRequest() # ApiMeetingMeetingIdSummaryPutRequest | 

    try:
        # Update meeting summary part
        api_instance.api_meeting_meeting_id_summary_put(api_key, meeting_id, api_meeting_meeting_id_summary_put_request)
    except Exception as e:
        print("Exception when calling MeetingManagementApi->api_meeting_meeting_id_summary_put: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **meeting_id** | **str**| Meeting ID | 
 **api_meeting_meeting_id_summary_put_request** | [**ApiMeetingMeetingIdSummaryPutRequest**](ApiMeetingMeetingIdSummaryPutRequest.md)|  | 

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
**200** | Summary part successfully updated |  -  |
**400** | Meeting is not ready or wrong template/entity |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_meeting_put**
> api_meeting_put(api_key, api_meeting_put_request)

Rename meeting

Change meeting title

### Example


```python
import openapi_client
from openapi_client.models.api_meeting_put_request import ApiMeetingPutRequest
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
    api_instance = openapi_client.MeetingManagementApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    api_meeting_put_request = openapi_client.ApiMeetingPutRequest() # ApiMeetingPutRequest | 

    try:
        # Rename meeting
        api_instance.api_meeting_put(api_key, api_meeting_put_request)
    except Exception as e:
        print("Exception when calling MeetingManagementApi->api_meeting_put: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **api_meeting_put_request** | [**ApiMeetingPutRequest**](ApiMeetingPutRequest.md)|  | 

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
**200** | Meeting title successfully updated |  -  |
**400** | Meeting is not ready |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_undo_clear_transcript_post**
> ApiUndoClearTranscriptPost200Response api_undo_clear_transcript_post(api_key, api_undo_clear_transcript_post_request)

Restore cleared transcript

Restores previously cleared meeting transcript

### Example


```python
import openapi_client
from openapi_client.models.api_undo_clear_transcript_post200_response import ApiUndoClearTranscriptPost200Response
from openapi_client.models.api_undo_clear_transcript_post_request import ApiUndoClearTranscriptPostRequest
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
    api_instance = openapi_client.MeetingManagementApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    api_undo_clear_transcript_post_request = openapi_client.ApiUndoClearTranscriptPostRequest() # ApiUndoClearTranscriptPostRequest | 

    try:
        # Restore cleared transcript
        api_response = api_instance.api_undo_clear_transcript_post(api_key, api_undo_clear_transcript_post_request)
        print("The response of MeetingManagementApi->api_undo_clear_transcript_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling MeetingManagementApi->api_undo_clear_transcript_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **api_undo_clear_transcript_post_request** | [**ApiUndoClearTranscriptPostRequest**](ApiUndoClearTranscriptPostRequest.md)|  | 

### Return type

[**ApiUndoClearTranscriptPost200Response**](ApiUndoClearTranscriptPost200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Transcript successfully restored |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

