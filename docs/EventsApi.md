# tiru_pay_service_api.EventsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_event_ping_service**](EventsApi.md#create_event_ping_service) | **POST** /event-pings | Send An Event Ping
[**create_event_pings_batch_service**](EventsApi.md#create_event_pings_batch_service) | **POST** /event-pings/batch | Send Many Event Pings


# **create_event_ping_service**
> EventPingPublic create_event_ping_service(event_ping_create)

Send An Event Ping

Record that a customer did something, e.g. logged in.

The event type is named by its key and must exist and not be archived.

Args:
    session (Session): Database session.
    service_ids (list[str] | None): Services the principal may write to; None if unrestricted.
    ping (EventPingCreate): The customer, the event type's key and optionally when it happened.

Returns:
    EventPing: The recorded ping.

Raises:
    HTTPException: 404 if the customer doesn't exist or is out of scope; 400 for an unknown or archived event type;
        422 for a moment in
    the future.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.event_ping_create import EventPingCreate
from tiru_pay_service_api.models.event_ping_public import EventPingPublic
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
    api_instance = tiru_pay_service_api.EventsApi(api_client)
    event_ping_create = tiru_pay_service_api.EventPingCreate() # EventPingCreate | 

    try:
        # Send An Event Ping
        api_response = api_instance.create_event_ping_service(event_ping_create)
        print("The response of EventsApi->create_event_ping_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EventsApi->create_event_ping_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_ping_create** | [**EventPingCreate**](EventPingCreate.md)|  | 

### Return type

[**EventPingPublic**](EventPingPublic.md)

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

# **create_event_pings_batch_service**
> EventPingBatchResult create_event_pings_batch_service(event_ping_batch_create)

Send Many Event Pings

Record up to 500 pings in one request, e.g. to drain a buffer.

All or none: if one ping is invalid, nothing is recorded and the error names its index.

Args:
    session (Session): Database session.
    service_ids (list[str] | None): Services the principal may write to; None if unrestricted.
    batch (EventPingBatchCreate): The pings, each as for a single ping.

Returns:
    EventPingBatchResult: The number of recorded pings.

Raises:
    HTTPException: 404 if a customer doesn't exist or is out of scope; 400 for an unknown or archived event type;
        422 for an empty or
    too large batch, or a moment in the future.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.event_ping_batch_create import EventPingBatchCreate
from tiru_pay_service_api.models.event_ping_batch_result import EventPingBatchResult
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
    api_instance = tiru_pay_service_api.EventsApi(api_client)
    event_ping_batch_create = tiru_pay_service_api.EventPingBatchCreate() # EventPingBatchCreate | 

    try:
        # Send Many Event Pings
        api_response = api_instance.create_event_pings_batch_service(event_ping_batch_create)
        print("The response of EventsApi->create_event_pings_batch_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EventsApi->create_event_pings_batch_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **event_ping_batch_create** | [**EventPingBatchCreate**](EventPingBatchCreate.md)|  | 

### Return type

[**EventPingBatchResult**](EventPingBatchResult.md)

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

