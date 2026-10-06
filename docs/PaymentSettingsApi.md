# tiru_pay_service_api.PaymentSettingsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**authorize_mollie_payment_settings_service**](PaymentSettingsApi.md#authorize_mollie_payment_settings_service) | **POST** /payment_settings/{service_id}/mollie/authorize | Authorize Mollie
[**choose_mollie_profile_payment_settings_service**](PaymentSettingsApi.md#choose_mollie_profile_payment_settings_service) | **POST** /payment_settings/{service_id}/mollie/profile | Choose Mollie Profile
[**get_mollie_status_payment_settings_service**](PaymentSettingsApi.md#get_mollie_status_payment_settings_service) | **GET** /payment_settings/{service_id}/mollie/status | Get Mollie Connection Status
[**get_payment_settings_service**](PaymentSettingsApi.md#get_payment_settings_service) | **GET** /payment_settings/{service_id} | Get Payment Settings
[**list_mollie_profiles_payment_settings_service**](PaymentSettingsApi.md#list_mollie_profiles_payment_settings_service) | **GET** /payment_settings/{service_id}/mollie/profiles | List Mollie Profiles
[**update_payment_settings_service**](PaymentSettingsApi.md#update_payment_settings_service) | **PATCH** /payment_settings/{service_id} | Update Payment Settings


# **authorize_mollie_payment_settings_service**
> AuthorizeMollieResponse authorize_mollie_payment_settings_service(service_id, authorize_mollie_request)

Authorize Mollie

Start (or restart) the Mollie OAuth Connect authorization flow for a service.

Safe to call again on an already-connected service (e.g. to recover from
connection issues) — it reuses the existing Partner OAuth object instead
of creating a duplicate.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.authorize_mollie_request import AuthorizeMollieRequest
from tiru_pay_service_api.models.authorize_mollie_response import AuthorizeMollieResponse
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
    api_instance = tiru_pay_service_api.PaymentSettingsApi(api_client)
    service_id = 'service_id_example' # str | 
    authorize_mollie_request = tiru_pay_service_api.AuthorizeMollieRequest() # AuthorizeMollieRequest | 

    try:
        # Authorize Mollie
        api_response = api_instance.authorize_mollie_payment_settings_service(service_id, authorize_mollie_request)
        print("The response of PaymentSettingsApi->authorize_mollie_payment_settings_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentSettingsApi->authorize_mollie_payment_settings_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **authorize_mollie_request** | [**AuthorizeMollieRequest**](AuthorizeMollieRequest.md)|  | 

### Return type

[**AuthorizeMollieResponse**](AuthorizeMollieResponse.md)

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

# **choose_mollie_profile_payment_settings_service**
> ServicePaymentSettingsPublicAdmin choose_mollie_profile_payment_settings_service(service_id, choose_mollie_profile_request)

Choose Mollie Profile

Choose the active Mollie profile for a connected service, and persist it locally.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.choose_mollie_profile_request import ChooseMollieProfileRequest
from tiru_pay_service_api.models.service_payment_settings_public_admin import ServicePaymentSettingsPublicAdmin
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
    api_instance = tiru_pay_service_api.PaymentSettingsApi(api_client)
    service_id = 'service_id_example' # str | 
    choose_mollie_profile_request = tiru_pay_service_api.ChooseMollieProfileRequest() # ChooseMollieProfileRequest | 

    try:
        # Choose Mollie Profile
        api_response = api_instance.choose_mollie_profile_payment_settings_service(service_id, choose_mollie_profile_request)
        print("The response of PaymentSettingsApi->choose_mollie_profile_payment_settings_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentSettingsApi->choose_mollie_profile_payment_settings_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **choose_mollie_profile_request** | [**ChooseMollieProfileRequest**](ChooseMollieProfileRequest.md)|  | 

### Return type

[**ServicePaymentSettingsPublicAdmin**](ServicePaymentSettingsPublicAdmin.md)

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

# **get_mollie_status_payment_settings_service**
> MollieStatusResponse get_mollie_status_payment_settings_service(service_id)

Get Mollie Connection Status

Get the live connection status of a service's Mollie account, for the status chip / reauthorize CTA.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.mollie_status_response import MollieStatusResponse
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
    api_instance = tiru_pay_service_api.PaymentSettingsApi(api_client)
    service_id = 'service_id_example' # str | 

    try:
        # Get Mollie Connection Status
        api_response = api_instance.get_mollie_status_payment_settings_service(service_id)
        print("The response of PaymentSettingsApi->get_mollie_status_payment_settings_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentSettingsApi->get_mollie_status_payment_settings_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 

### Return type

[**MollieStatusResponse**](MollieStatusResponse.md)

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

# **get_payment_settings_service**
> ServicePaymentSettingsPublicAdmin get_payment_settings_service(service_id)

Get Payment Settings

Get the ServicePaymentSettings for a service, defaulting to all-disabled if none exist yet.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_payment_settings_public_admin import ServicePaymentSettingsPublicAdmin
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
    api_instance = tiru_pay_service_api.PaymentSettingsApi(api_client)
    service_id = 'service_id_example' # str | 

    try:
        # Get Payment Settings
        api_response = api_instance.get_payment_settings_service(service_id)
        print("The response of PaymentSettingsApi->get_payment_settings_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentSettingsApi->get_payment_settings_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 

### Return type

[**ServicePaymentSettingsPublicAdmin**](ServicePaymentSettingsPublicAdmin.md)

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

# **list_mollie_profiles_payment_settings_service**
> List[Dict[str, object]] list_mollie_profiles_payment_settings_service(service_id)

List Mollie Profiles

List the Mollie profiles available to a connected service, for the profile picker.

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
    api_instance = tiru_pay_service_api.PaymentSettingsApi(api_client)
    service_id = 'service_id_example' # str | 

    try:
        # List Mollie Profiles
        api_response = api_instance.list_mollie_profiles_payment_settings_service(service_id)
        print("The response of PaymentSettingsApi->list_mollie_profiles_payment_settings_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentSettingsApi->list_mollie_profiles_payment_settings_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 

### Return type

**List[Dict[str, object]]**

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

# **update_payment_settings_service**
> ServicePaymentSettingsPublicAdmin update_payment_settings_service(service_id, service_payment_settings_update)

Update Payment Settings

Update the enable/disable flags on a service's payment settings.

mollie_profile_id cannot be set here — it must be chosen via
POST /payment_settings/{service_id}/mollie/profile, which also
propagates the choice to the Payment Processor.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_payment_settings_public_admin import ServicePaymentSettingsPublicAdmin
from tiru_pay_service_api.models.service_payment_settings_update import ServicePaymentSettingsUpdate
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
    api_instance = tiru_pay_service_api.PaymentSettingsApi(api_client)
    service_id = 'service_id_example' # str | 
    service_payment_settings_update = tiru_pay_service_api.ServicePaymentSettingsUpdate() # ServicePaymentSettingsUpdate | 

    try:
        # Update Payment Settings
        api_response = api_instance.update_payment_settings_service(service_id, service_payment_settings_update)
        print("The response of PaymentSettingsApi->update_payment_settings_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentSettingsApi->update_payment_settings_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **service_payment_settings_update** | [**ServicePaymentSettingsUpdate**](ServicePaymentSettingsUpdate.md)|  | 

### Return type

[**ServicePaymentSettingsPublicAdmin**](ServicePaymentSettingsPublicAdmin.md)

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

