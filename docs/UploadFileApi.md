# openapi_client.UploadFileApi

All URIs are relative to *https://backend.mymeet.ai*

Method | HTTP request | Description
------------- | ------------- | -------------
[**api_video_post**](UploadFileApi.md#api_video_post) | **POST** /api/video | Upload file


# **api_video_post**
> ApiVideoPost200Response api_video_post(api_key, chunk_number, chunk_total, id, filename, file, template_name, local_time=local_time, title=title, speakers_number=speakers_number, meeting_id=meeting_id)

Upload file

Upload audio or video file by chunks and process it. See sample code [here](https://github.com/MyMeetAI/API-Docs/tree/main?tab=readme-ov-file#upload-file).

### Example


```python
import openapi_client
from openapi_client.models.api_video_post200_response import ApiVideoPost200Response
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
    api_instance = openapi_client.UploadFileApi(api_client)
    api_key = None # object | Contact [sales team](https://mymeet.ai/contact) to get your API key.
    chunk_number = 56 # int | Current chunk number
    chunk_total = 56 # int | Total number of chunks
    id = 'id_example' # str | Unique file id. Use [uuid](https://www.uuidgenerator.net/) for this
    filename = 'filename_example' # str | File name with extension
    file = None # bytearray | Bytes of current chunk
    template_name = openapi_client.Templates() # Templates | 
    local_time = '2013-10-20T19:20:30+01:00' # datetime | String local datetime (optional)
    title = 'title_example' # str | Meeting title (optional)
    speakers_number = 0 # int | Number of speakers in the recording (optional) (default to 0)
    meeting_id = 'meeting_id_example' # str | Unique meeting identifier. Auto-generated if not provided (optional)

    try:
        # Upload file
        api_response = api_instance.api_video_post(api_key, chunk_number, chunk_total, id, filename, file, template_name, local_time=local_time, title=title, speakers_number=speakers_number, meeting_id=meeting_id)
        print("The response of UploadFileApi->api_video_post:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling UploadFileApi->api_video_post: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **api_key** | [**object**](object.md)| Contact [sales team](https://mymeet.ai/contact) to get your API key. | 
 **chunk_number** | **int**| Current chunk number | 
 **chunk_total** | **int**| Total number of chunks | 
 **id** | **str**| Unique file id. Use [uuid](https://www.uuidgenerator.net/) for this | 
 **filename** | **str**| File name with extension | 
 **file** | **bytearray**| Bytes of current chunk | 
 **template_name** | [**Templates**](Templates.md)|  | 
 **local_time** | **datetime**| String local datetime | [optional] 
 **title** | **str**| Meeting title | [optional] 
 **speakers_number** | **int**| Number of speakers in the recording | [optional] [default to 0]
 **meeting_id** | **str**| Unique meeting identifier. Auto-generated if not provided | [optional] 

### Return type

[**ApiVideoPost200Response**](ApiVideoPost200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Loaded chunk chunk_number / chunk_total. If last chunk, this returns meeting_id |  -  |
**401** | Unauthorized |  -  |
**402** | Your minutes are over |  -  |
**409** | File is already uploaded |  -  |
**414** | File size exceeds 3 GB |  -  |
**415** | Unsupported file type |  -  |
**426** | Not enough minutes to process file |  -  |
**432** | Upgrade to Pro or Ultra to upload files over 1 GB |  -  |
**433** | Duration lower 30 sec |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

