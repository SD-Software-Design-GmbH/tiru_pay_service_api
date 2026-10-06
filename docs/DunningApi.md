# tiru_pay_service_api.DunningApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_dunning_policy_service**](DunningApi.md#create_dunning_policy_service) | **POST** /dunning/policy | Create Dunning Policy
[**get_dunning_policy_service**](DunningApi.md#get_dunning_policy_service) | **GET** /dunning/policy | Get Dunning Policy
[**update_dunning_policy_service**](DunningApi.md#update_dunning_policy_service) | **PATCH** /dunning/policy | Update Dunning Policy


# **create_dunning_policy_service**
> DunningPolicyPublic create_dunning_policy_service(service_id, dunning_policy_create)

Create Dunning Policy

Create a service's dunning policy, with its initial tier ladder if `tiers` is
provided. A service with no policy (or an inactive one) is never automatically
dunned - creating and activating a policy is what opts a service into escalation.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.dunning_policy_create import DunningPolicyCreate
from tiru_pay_service_api.models.dunning_policy_public import DunningPolicyPublic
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
    api_instance = tiru_pay_service_api.DunningApi(api_client)
    service_id = 'service_id_example' # str | 
    dunning_policy_create = tiru_pay_service_api.DunningPolicyCreate() # DunningPolicyCreate | 

    try:
        # Create Dunning Policy
        api_response = api_instance.create_dunning_policy_service(service_id, dunning_policy_create)
        print("The response of DunningApi->create_dunning_policy_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DunningApi->create_dunning_policy_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **dunning_policy_create** | [**DunningPolicyCreate**](DunningPolicyCreate.md)|  | 

### Return type

[**DunningPolicyPublic**](DunningPolicyPublic.md)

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

# **get_dunning_policy_service**
> DunningPolicyPublic get_dunning_policy_service(service_id)

Get Dunning Policy

Fetch a service's dunning policy, including its tier ladder.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.dunning_policy_public import DunningPolicyPublic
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
    api_instance = tiru_pay_service_api.DunningApi(api_client)
    service_id = 'service_id_example' # str | 

    try:
        # Get Dunning Policy
        api_response = api_instance.get_dunning_policy_service(service_id)
        print("The response of DunningApi->get_dunning_policy_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DunningApi->get_dunning_policy_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 

### Return type

[**DunningPolicyPublic**](DunningPolicyPublic.md)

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

# **update_dunning_policy_service**
> DunningPolicyPublic update_dunning_policy_service(service_id, dunning_policy_update)

Update Dunning Policy

Update a service's existing dunning policy, replacing its tier ladder atomically
if `tiers` is provided. A tier that has ever fired (has a DunningNotice
referencing it) cannot be removed, only updated in place.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.dunning_policy_public import DunningPolicyPublic
from tiru_pay_service_api.models.dunning_policy_update import DunningPolicyUpdate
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
    api_instance = tiru_pay_service_api.DunningApi(api_client)
    service_id = 'service_id_example' # str | 
    dunning_policy_update = tiru_pay_service_api.DunningPolicyUpdate() # DunningPolicyUpdate | 

    try:
        # Update Dunning Policy
        api_response = api_instance.update_dunning_policy_service(service_id, dunning_policy_update)
        print("The response of DunningApi->update_dunning_policy_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DunningApi->update_dunning_policy_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **dunning_policy_update** | [**DunningPolicyUpdate**](DunningPolicyUpdate.md)|  | 

### Return type

[**DunningPolicyPublic**](DunningPolicyPublic.md)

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

