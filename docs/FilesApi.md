# tiru_pay_service_api.FilesApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**download_file_by_id_service**](FilesApi.md#download_file_by_id_service) | **GET** /files/{file_id}/download | Download File
[**get_file_by_id_service**](FilesApi.md#get_file_by_id_service) | **GET** /files/{file_id} | Get File
[**get_files_service**](FilesApi.md#get_files_service) | **GET** /files/ | Get Files
[**stream_file_by_id_service**](FilesApi.md#stream_file_by_id_service) | **GET** /files/{file_id}/stream | Stream File


# **download_file_by_id_service**
> FileDownloadUrl download_file_by_id_service(file_id, format=format, aspect_ratio=aspect_ratio, redirect=redirect)

Download File

Returns a time-limited download URL for the file, or redirects to it with `redirect=true`

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.file_download_url import FileDownloadUrl
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.FilesApi(api_client)
    file_id = 'file_id_example' # str | 
    format = tiru_pay_service_api.FileVariantFormat() # FileVariantFormat |  (optional)
    aspect_ratio = tiru_pay_service_api.FileVariantAspectRatio() # FileVariantAspectRatio |  (optional)
    redirect = False # bool |  (optional) (default to False)

    try:
        # Download File
        api_response = api_instance.download_file_by_id_service(file_id, format=format, aspect_ratio=aspect_ratio, redirect=redirect)
        print("The response of FilesApi->download_file_by_id_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilesApi->download_file_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_id** | **str**|  | 
 **format** | [**FileVariantFormat**](.md)|  | [optional] 
 **aspect_ratio** | [**FileVariantAspectRatio**](.md)|  | [optional] 
 **redirect** | **bool**|  | [optional] [default to False]

### Return type

[**FileDownloadUrl**](FileDownloadUrl.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**307** | Redirect to the download URL (with &#x60;redirect&#x3D;true&#x60;) |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_file_by_id_service**
> FilePublic get_file_by_id_service(file_id)

Get File

Returns the metadata for a single file.

Unauthenticated callers and regular users receive a `FilePublicLite`
response. Services and admins receive the full `FilePublic` object.
Returns `404` for both missing files and files the caller may not access,
to prevent enumeration.

Args:
    session: database session
    file_id: ID of the file to retrieve
    principal: authenticated principal, or None for unauthenticated requests

Returns:
    FilePublic | FilePublicLite: file metadata; shape depends on caller role

Raises:
    HTTPException 404: if the file does not exist or the caller lacks access

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.file_public import FilePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.FilesApi(api_client)
    file_id = 'file_id_example' # str | 

    try:
        # Get File
        api_response = api_instance.get_file_by_id_service(file_id)
        print("The response of FilesApi->get_file_by_id_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilesApi->get_file_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_id** | **str**|  | 

### Return type

[**FilePublic**](FilePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_files_service**
> PaginatedResultFilePublic get_files_service(offset=offset, limit=limit, service_id=service_id, organization_id=organization_id, uploaded_by=uploaded_by, query=query, start=start, end=end, s3_configuration_id=s3_configuration_id, bucket_name=bucket_name, deleted=deleted, categories=categories)

Get Files

Lists files accessible to the authenticated service or admin.

If both `service_id` and `organization_id` are omitted and the principal
has access to exactly one service, that service is used automatically.
Superadmins may omit both to query across all services/organizations.

Args:
    session: database session
    principal: authenticated service or admin principal
    offset: number of records to skip
    limit: maximum number of records to return
    service_id: filter by service
    organization_id: filter by organization (matches all files under the
        organization, including its services' files); ADMIN/SUPERADMIN only
    uploaded_by: filter by uploader user ID
    query: search string matched against filename, S3 key, bucket, and content type
    start: lower bound on `created_at` (inclusive)
    end: upper bound on `created_at` (inclusive)
    s3_configuration_id: filter by S3 configuration
    bucket_name: filter by S3 bucket name
    deleted: True for deleted files only, False for active files only, None for all
    categories: The categories in which the files may reside

Returns:
    PaginatedResult[FilePublic]: paginated list of files matching the filters

Raises:
    HTTPException 400: if neither `service_id` nor `organization_id` is required but not provided, or if `end` <= `start`
    HTTPException 403: if the principal does not have access to the requested service/organization
    HTTPException 404: if the `uploaded_by` user does not exist or is not in the service

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.file_category import FileCategory
from tiru_pay_service_api.models.paginated_result_file_public import PaginatedResultFilePublic
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.FilesApi(api_client)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)
    service_id = 'service_id_example' # str |  (optional)
    organization_id = 'organization_id_example' # str |  (optional)
    uploaded_by = 'uploaded_by_example' # str |  (optional)
    query = 'query_example' # str |  (optional)
    start = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    end = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    s3_configuration_id = 's3_configuration_id_example' # str |  (optional)
    bucket_name = 'bucket_name_example' # str |  (optional)
    deleted = True # bool |  (optional)
    categories = [tiru_pay_service_api.FileCategory()] # List[FileCategory] | Filter by file categories (optional)

    try:
        # Get Files
        api_response = api_instance.get_files_service(offset=offset, limit=limit, service_id=service_id, organization_id=organization_id, uploaded_by=uploaded_by, query=query, start=start, end=end, s3_configuration_id=s3_configuration_id, bucket_name=bucket_name, deleted=deleted, categories=categories)
        print("The response of FilesApi->get_files_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling FilesApi->get_files_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]
 **service_id** | **str**|  | [optional] 
 **organization_id** | **str**|  | [optional] 
 **uploaded_by** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 
 **start** | **datetime**|  | [optional] 
 **end** | **datetime**|  | [optional] 
 **s3_configuration_id** | **str**|  | [optional] 
 **bucket_name** | **str**|  | [optional] 
 **deleted** | **bool**|  | [optional] 
 **categories** | [**List[FileCategory]**](FileCategory.md)| Filter by file categories | [optional] 

### Return type

[**PaginatedResultFilePublic**](PaginatedResultFilePublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **stream_file_by_id_service**
> stream_file_by_id_service(file_id, chunk_size=chunk_size, format=format, aspect_ratio=aspect_ratio)

Stream File

Streams a file using the TiruPay API server

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://host.docker.internal:8100/service
# See configuration.py for a list of all supported configuration parameters.
configuration = tiru_pay_service_api.Configuration(
    host = "http://host.docker.internal:8100/service"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with tiru_pay_service_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = tiru_pay_service_api.FilesApi(api_client)
    file_id = 'file_id_example' # str | 
    chunk_size = 8192 # int |  (optional) (default to 8192)
    format = tiru_pay_service_api.FileVariantFormat() # FileVariantFormat |  (optional)
    aspect_ratio = tiru_pay_service_api.FileVariantAspectRatio() # FileVariantAspectRatio |  (optional)

    try:
        # Stream File
        api_instance.stream_file_by_id_service(file_id, chunk_size=chunk_size, format=format, aspect_ratio=aspect_ratio)
    except Exception as e:
        print("Exception when calling FilesApi->stream_file_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **file_id** | **str**|  | 
 **chunk_size** | **int**|  | [optional] [default to 8192]
 **format** | [**FileVariantFormat**](.md)|  | [optional] 
 **aspect_ratio** | [**FileVariantAspectRatio**](.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

