# tiru_pay_service_api.RedirectWhitelistApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_redirect_whitelist_entry_service**](RedirectWhitelistApi.md#create_redirect_whitelist_entry_service) | **POST** /redirect-whitelist/ | Create Redirect Whitelist Entry
[**delete_redirect_whitelist_entry_service**](RedirectWhitelistApi.md#delete_redirect_whitelist_entry_service) | **DELETE** /redirect-whitelist/{entry_id} | Delete Redirect Whitelist Entry
[**get_all_redirect_whitelist_entries_service**](RedirectWhitelistApi.md#get_all_redirect_whitelist_entries_service) | **GET** /redirect-whitelist/ | Get All Redirect Whitelist Entries
[**get_redirect_whitelist_entry_by_id_service**](RedirectWhitelistApi.md#get_redirect_whitelist_entry_by_id_service) | **GET** /redirect-whitelist/{entry_id} | Get Redirect Whitelist Entry By Id
[**update_redirect_whitelist_entry_service**](RedirectWhitelistApi.md#update_redirect_whitelist_entry_service) | **PATCH** /redirect-whitelist/{entry_id} | Update Redirect Whitelist Entry


# **create_redirect_whitelist_entry_service**
> ServiceRedirectWhitelistPublic create_redirect_whitelist_entry_service(service_id, service_redirect_whitelist_create)

Create Redirect Whitelist Entry

Create a new redirect whitelist entry

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_redirect_whitelist_create import ServiceRedirectWhitelistCreate
from tiru_pay_service_api.models.service_redirect_whitelist_public import ServiceRedirectWhitelistPublic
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
    api_instance = tiru_pay_service_api.RedirectWhitelistApi(api_client)
    service_id = 'service_id_example' # str | 
    service_redirect_whitelist_create = tiru_pay_service_api.ServiceRedirectWhitelistCreate() # ServiceRedirectWhitelistCreate | 

    try:
        # Create Redirect Whitelist Entry
        api_response = api_instance.create_redirect_whitelist_entry_service(service_id, service_redirect_whitelist_create)
        print("The response of RedirectWhitelistApi->create_redirect_whitelist_entry_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RedirectWhitelistApi->create_redirect_whitelist_entry_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **service_redirect_whitelist_create** | [**ServiceRedirectWhitelistCreate**](ServiceRedirectWhitelistCreate.md)|  | 

### Return type

[**ServiceRedirectWhitelistPublic**](ServiceRedirectWhitelistPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_redirect_whitelist_entry_service**
> delete_redirect_whitelist_entry_service(entry_id)

Delete Redirect Whitelist Entry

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
    api_instance = tiru_pay_service_api.RedirectWhitelistApi(api_client)
    entry_id = 'entry_id_example' # str | 

    try:
        # Delete Redirect Whitelist Entry
        api_instance.delete_redirect_whitelist_entry_service(entry_id)
    except Exception as e:
        print("Exception when calling RedirectWhitelistApi->delete_redirect_whitelist_entry_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entry_id** | **str**|  | 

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
**204** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_all_redirect_whitelist_entries_service**
> PaginatedResultServiceRedirectWhitelistPublic get_all_redirect_whitelist_entries_service(limit=limit, offset=offset, is_active=is_active, service_id=service_id, query=query)

Get All Redirect Whitelist Entries

Retrieve all redirect whitelist entries for the current service

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_service_redirect_whitelist_public import PaginatedResultServiceRedirectWhitelistPublic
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
    api_instance = tiru_pay_service_api.RedirectWhitelistApi(api_client)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)
    is_active = True # bool |  (optional)
    service_id = 'service_id_example' # str |  (optional)
    query = 'query_example' # str |  (optional)

    try:
        # Get All Redirect Whitelist Entries
        api_response = api_instance.get_all_redirect_whitelist_entries_service(limit=limit, offset=offset, is_active=is_active, service_id=service_id, query=query)
        print("The response of RedirectWhitelistApi->get_all_redirect_whitelist_entries_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RedirectWhitelistApi->get_all_redirect_whitelist_entries_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]
 **is_active** | **bool**|  | [optional] 
 **service_id** | **str**|  | [optional] 
 **query** | **str**|  | [optional] 

### Return type

[**PaginatedResultServiceRedirectWhitelistPublic**](PaginatedResultServiceRedirectWhitelistPublic.md)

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

# **get_redirect_whitelist_entry_by_id_service**
> ServiceRedirectWhitelistPublic get_redirect_whitelist_entry_by_id_service(entry_id)

Get Redirect Whitelist Entry By Id

Retrieve a redirect whitelist entry by its unique identifier

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_redirect_whitelist_public import ServiceRedirectWhitelistPublic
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
    api_instance = tiru_pay_service_api.RedirectWhitelistApi(api_client)
    entry_id = 'entry_id_example' # str | 

    try:
        # Get Redirect Whitelist Entry By Id
        api_response = api_instance.get_redirect_whitelist_entry_by_id_service(entry_id)
        print("The response of RedirectWhitelistApi->get_redirect_whitelist_entry_by_id_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RedirectWhitelistApi->get_redirect_whitelist_entry_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entry_id** | **str**|  | 

### Return type

[**ServiceRedirectWhitelistPublic**](ServiceRedirectWhitelistPublic.md)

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

# **update_redirect_whitelist_entry_service**
> ServiceRedirectWhitelistPublic update_redirect_whitelist_entry_service(entry_id, service_redirect_whitelist_update)

Update Redirect Whitelist Entry

Update an existing redirect whitelist entry

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_redirect_whitelist_public import ServiceRedirectWhitelistPublic
from tiru_pay_service_api.models.service_redirect_whitelist_update import ServiceRedirectWhitelistUpdate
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
    api_instance = tiru_pay_service_api.RedirectWhitelistApi(api_client)
    entry_id = 'entry_id_example' # str | 
    service_redirect_whitelist_update = tiru_pay_service_api.ServiceRedirectWhitelistUpdate() # ServiceRedirectWhitelistUpdate | 

    try:
        # Update Redirect Whitelist Entry
        api_response = api_instance.update_redirect_whitelist_entry_service(entry_id, service_redirect_whitelist_update)
        print("The response of RedirectWhitelistApi->update_redirect_whitelist_entry_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling RedirectWhitelistApi->update_redirect_whitelist_entry_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **entry_id** | **str**|  | 
 **service_redirect_whitelist_update** | [**ServiceRedirectWhitelistUpdate**](ServiceRedirectWhitelistUpdate.md)|  | 

### Return type

[**ServiceRedirectWhitelistPublic**](ServiceRedirectWhitelistPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

