# tiru_pay_service_api.GdprApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_gdpr_customer_disclosure_service**](GdprApi.md#get_gdpr_customer_disclosure_service) | **GET** /gdpr/customer/{customer_id} | Gdpr Customer Disclosure
[**get_gdpr_user_disclosure_service**](GdprApi.md#get_gdpr_user_disclosure_service) | **GET** /gdpr/user/{user_id} | Gdpr User Disclosure


# **get_gdpr_customer_disclosure_service**
> Dict[str, Optional[object]] get_gdpr_customer_disclosure_service(customer_id)

Gdpr Customer Disclosure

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
    api_instance = tiru_pay_service_api.GdprApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Gdpr Customer Disclosure
        api_response = api_instance.get_gdpr_customer_disclosure_service(customer_id)
        print("The response of GdprApi->get_gdpr_customer_disclosure_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GdprApi->get_gdpr_customer_disclosure_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

**Dict[str, Optional[object]]**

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

# **get_gdpr_user_disclosure_service**
> Dict[str, Optional[object]] get_gdpr_user_disclosure_service(user_id)

Gdpr User Disclosure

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
    api_instance = tiru_pay_service_api.GdprApi(api_client)
    user_id = 'user_id_example' # str | 

    try:
        # Gdpr User Disclosure
        api_response = api_instance.get_gdpr_user_disclosure_service(user_id)
        print("The response of GdprApi->get_gdpr_user_disclosure_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling GdprApi->get_gdpr_user_disclosure_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **user_id** | **str**|  | 

### Return type

**Dict[str, Optional[object]]**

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

