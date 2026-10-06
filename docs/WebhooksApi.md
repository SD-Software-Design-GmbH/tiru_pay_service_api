# tiru_pay_service_api.WebhooksApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_webhook_registry_service**](WebhooksApi.md#create_webhook_registry_service) | **POST** /webhooks/registry | Create Webhook Registry
[**get_all_webhook_registries_service**](WebhooksApi.md#get_all_webhook_registries_service) | **GET** /webhooks/registry/ | Get All Webhook Registries
[**get_webhook_log_by_id_service**](WebhooksApi.md#get_webhook_log_by_id_service) | **GET** /webhooks/logs/{log_id} | Get Webhook Log By Id
[**get_webhook_logs_service**](WebhooksApi.md#get_webhook_logs_service) | **GET** /webhooks/logs/ | Get Webhook Logs
[**get_webhook_registry_by_id_service**](WebhooksApi.md#get_webhook_registry_by_id_service) | **GET** /webhooks/registry/{registry_id} | Get Webhook Registry By Id
[**test_webhook_registry_service**](WebhooksApi.md#test_webhook_registry_service) | **POST** /webhooks/registry/{registry_id}/test | Test Webhook Registry
[**update_webhook_registry_service**](WebhooksApi.md#update_webhook_registry_service) | **PATCH** /webhooks/registry/{registry_id} | Update Webhook Registry


# **create_webhook_registry_service**
> WebhookRegistryCreateResponse create_webhook_registry_service(service_id, webhook_registry_create)

Create Webhook Registry

Create a new webhook registry entry

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.webhook_registry_create import WebhookRegistryCreate
from tiru_pay_service_api.models.webhook_registry_create_response import WebhookRegistryCreateResponse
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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    service_id = 'service_id_example' # str | 
    webhook_registry_create = tiru_pay_service_api.WebhookRegistryCreate() # WebhookRegistryCreate | 

    try:
        # Create Webhook Registry
        api_response = api_instance.create_webhook_registry_service(service_id, webhook_registry_create)
        print("The response of WebhooksApi->create_webhook_registry_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->create_webhook_registry_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **webhook_registry_create** | [**WebhookRegistryCreate**](WebhookRegistryCreate.md)|  | 

### Return type

[**WebhookRegistryCreateResponse**](WebhookRegistryCreateResponse.md)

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

# **get_all_webhook_registries_service**
> PaginatedResultWebhookRegistryPublic get_all_webhook_registries_service(limit=limit, offset=offset, is_active=is_active, service_id=service_id, query=query)

Get All Webhook Registries

Retrieve all webhook registry entries for the current service

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_webhook_registry_public import PaginatedResultWebhookRegistryPublic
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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)
    is_active = True # bool |  (optional)
    service_id = 'service_id_example' # str |  (optional)
    query = 'query_example' # str |  (optional)

    try:
        # Get All Webhook Registries
        api_response = api_instance.get_all_webhook_registries_service(limit=limit, offset=offset, is_active=is_active, service_id=service_id, query=query)
        print("The response of WebhooksApi->get_all_webhook_registries_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_all_webhook_registries_service: %s\n" % e)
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

[**PaginatedResultWebhookRegistryPublic**](PaginatedResultWebhookRegistryPublic.md)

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

# **get_webhook_log_by_id_service**
> WebhookLog get_webhook_log_by_id_service(log_id)

Get Webhook Log By Id

Retrieve a webhook log entry by its unique identifier

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.webhook_log import WebhookLog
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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    log_id = 'log_id_example' # str | 

    try:
        # Get Webhook Log By Id
        api_response = api_instance.get_webhook_log_by_id_service(log_id)
        print("The response of WebhooksApi->get_webhook_log_by_id_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_webhook_log_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **log_id** | **str**|  | 

### Return type

[**WebhookLog**](WebhookLog.md)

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

# **get_webhook_logs_service**
> PaginatedResultWebhookLogPublic get_webhook_logs_service(limit=limit, offset=offset, query=query, registry_id=registry_id, start=start, end=end, service_id=service_id)

Get Webhook Logs

Retrieve webhook logs for the current service

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_webhook_log_public import PaginatedResultWebhookLogPublic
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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    limit = 100 # int |  (optional) (default to 100)
    offset = 0 # int |  (optional) (default to 0)
    query = 'query_example' # str |  (optional)
    registry_id = 'registry_id_example' # str |  (optional)
    start = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    end = '2013-10-20T19:20:30+01:00' # datetime |  (optional)
    service_id = 'service_id_example' # str |  (optional)

    try:
        # Get Webhook Logs
        api_response = api_instance.get_webhook_logs_service(limit=limit, offset=offset, query=query, registry_id=registry_id, start=start, end=end, service_id=service_id)
        print("The response of WebhooksApi->get_webhook_logs_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_webhook_logs_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**|  | [optional] [default to 100]
 **offset** | **int**|  | [optional] [default to 0]
 **query** | **str**|  | [optional] 
 **registry_id** | **str**|  | [optional] 
 **start** | **datetime**|  | [optional] 
 **end** | **datetime**|  | [optional] 
 **service_id** | **str**|  | [optional] 

### Return type

[**PaginatedResultWebhookLogPublic**](PaginatedResultWebhookLogPublic.md)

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

# **get_webhook_registry_by_id_service**
> WebhookRegistryPublic get_webhook_registry_by_id_service(registry_id)

Get Webhook Registry By Id

Retrieve a webhook registry entry by its unique identifier

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.webhook_registry_public import WebhookRegistryPublic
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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    registry_id = 'registry_id_example' # str | 

    try:
        # Get Webhook Registry By Id
        api_response = api_instance.get_webhook_registry_by_id_service(registry_id)
        print("The response of WebhooksApi->get_webhook_registry_by_id_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->get_webhook_registry_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | **str**|  | 

### Return type

[**WebhookRegistryPublic**](WebhookRegistryPublic.md)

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

# **test_webhook_registry_service**
> object test_webhook_registry_service(registry_id)

Test Webhook Registry

Test a webhook registry entry by sending a test payload to the registered URL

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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    registry_id = 'registry_id_example' # str | 

    try:
        # Test Webhook Registry
        api_response = api_instance.test_webhook_registry_service(registry_id)
        print("The response of WebhooksApi->test_webhook_registry_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->test_webhook_registry_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | **str**|  | 

### Return type

**object**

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

# **update_webhook_registry_service**
> WebhookRegistryPublic update_webhook_registry_service(registry_id, webhook_registry_update)

Update Webhook Registry

Update an existing webhook registry entry

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.webhook_registry_public import WebhookRegistryPublic
from tiru_pay_service_api.models.webhook_registry_update import WebhookRegistryUpdate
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
    api_instance = tiru_pay_service_api.WebhooksApi(api_client)
    registry_id = 'registry_id_example' # str | 
    webhook_registry_update = tiru_pay_service_api.WebhookRegistryUpdate() # WebhookRegistryUpdate | 

    try:
        # Update Webhook Registry
        api_response = api_instance.update_webhook_registry_service(registry_id, webhook_registry_update)
        print("The response of WebhooksApi->update_webhook_registry_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling WebhooksApi->update_webhook_registry_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | **str**|  | 
 **webhook_registry_update** | [**WebhookRegistryUpdate**](WebhookRegistryUpdate.md)|  | 

### Return type

[**WebhookRegistryPublic**](WebhookRegistryPublic.md)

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

