# openapi_client.GetProcessedMeetingApi

All URIs are relative to *https://backend.mymeet.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_meeting_status_get**](GetProcessedMeetingApi.md#api_meeting_status_get) | **GET** /api/meeting/status | Get meeting status
[**api_storage_download_get**](GetProcessedMeetingApi.md#api_storage_download_get) | **GET** /api/storage/download | Download meeting
[**api_storage_list_get**](GetProcessedMeetingApi.md#api_storage_list_get) | **GET** /api/storage/list | Get list of meetings
[**api_video_report_get**](GetProcessedMeetingApi.md#api_video_report_get) | **GET** /api/video/report | Get meeting JSON


# **api_meeting_status_get**
> api_meeting_status_get(api_key, meeting_id)

Get meeting status

See sample code [here](https://github.com/MyMeetAI/API-Docs/tree/main?tab=readme-ov-file#get-meeting-status).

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
    api_instance = openapi_client.GetProcessedMeetingApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    meeting_id = 'meeting_id_example' # str | Meeting ID

    try:
        # Get meeting status
        api_instance.api_meeting_status_get(api_key, meeting_id)
    except Exception as e:
        print("Exception when calling GetProcessedMeetingApi->api_meeting_status_get: %s\n" % e)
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
**200** | Meeting status (processing, processed, failed, queued, new) |  -  |
**401** | Unauthorized |  -  |
**400** | Invalid meeting_id |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_storage_download_get**
> bytearray api_storage_download_get(api_key, meeting_id, template_name=template_name, format=format, timezone=timezone)

Download meeting

Download the followup in PDF, Docx, JSON or Markdown format. See sample code [here](https://github.com/MyMeetAI/API-Docs/tree/main?tab=readme-ov-file#download-followup).

### Example


```python
import openapi_client
from openapi_client.models.templates import Templates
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
    api_instance = openapi_client.GetProcessedMeetingApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    meeting_id = 'meeting_id_example' # str | Meeting ID
    template_name = openapi_client.Templates() # Templates | Template type for meeting processing. Defines the structure and style of output (optional)
    format = pdf # str |  (optional) (default to pdf)
    timezone = 'UTC' # str |  (optional)

    try:
        # Download meeting
        api_response = api_instance.api_storage_download_get(api_key, meeting_id, template_name=template_name, format=format, timezone=timezone)
        print("The response of GetProcessedMeetingApi->api_storage_download_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GetProcessedMeetingApi->api_storage_download_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **meeting_id** | **str**| Meeting ID | 
 **template_name** | [**Templates**](.md)| Template type for meeting processing. Defines the structure and style of output | [optional] 
 **format** | **str**|  | [optional] [default to pdf]
 **timezone** | **str**|  | [optional] 

### Return type

**bytearray**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/pdf

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Meeting file in chosen format |  -  |
**401** | Unauthorized |  -  |
**400** | Invalid meeting_id |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_storage_list_get**
> object api_storage_list_get(api_key, page, per_page, search=search)

Get list of meetings

See sample code [here](https://github.com/MyMeetAI/API-Docs/tree/main?tab=readme-ov-file#get-meeting-list).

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
    api_instance = openapi_client.GetProcessedMeetingApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    page = 56 # int | Page number
    per_page = 56 # int | Count of meetings per page
    search = 'search_example' # str | regex for searching by title (optional)

    try:
        # Get list of meetings
        api_response = api_instance.api_storage_list_get(api_key, page, per_page, search=search)
        print("The response of GetProcessedMeetingApi->api_storage_list_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GetProcessedMeetingApi->api_storage_list_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **page** | **int**| Page number | 
 **per_page** | **int**| Count of meetings per page | 
 **search** | **str**| regex for searching by title | [optional] 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | List of meetings in JSON format |  -  |
**401** | Unauthorized |  -  |
**400** | Bad request |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **api_video_report_get**
> object api_video_report_get(api_key, meeting_id)

Get meeting JSON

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
    api_instance = openapi_client.GetProcessedMeetingApi(api_client)
    api_key = 'api_key_example' # str | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    meeting_id = 'meeting_id_example' # str | Meeting ID

    try:
        # Get meeting JSON
        api_response = api_instance.api_video_report_get(api_key, meeting_id)
        print("The response of GetProcessedMeetingApi->api_video_report_get:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GetProcessedMeetingApi->api_video_report_get: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | **str**| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **meeting_id** | **str**| Meeting ID | 

### Return type

**object**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Meeting JSON |  -  |
**401** | Unauthorized |  -  |
**400** | Invalid meeting_id |  -  |
**403** | meeting is unavailable due to permissions |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

