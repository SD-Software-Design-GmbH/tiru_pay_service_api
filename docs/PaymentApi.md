# tiru_pay_service_api.PaymentApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_mandate_checkout_service**](PaymentApi.md#create_mandate_checkout_service) | **POST** /payment/mandates/checkout | Create Mandate
[**create_payment_config_service**](PaymentApi.md#create_payment_config_service) | **POST** /payment/config | Create Payment Method Config
[**create_redirect_mandate_checkout_service**](PaymentApi.md#create_redirect_mandate_checkout_service) | **POST** /payment/mandates/checkout-redirect | Create Redirect Mandate
[**delete_payment_config_service**](PaymentApi.md#delete_payment_config_service) | **DELETE** /payment/config/{config_id} | Delete Payment Method Config
[**get_mandate**](PaymentApi.md#get_mandate) | **GET** /payment/mandates/{mandate_id} | Get Mandate
[**get_payment_config_service**](PaymentApi.md#get_payment_config_service) | **GET** /payment/config/{service_id}/{payment_method_id} | Get Payment Method Config
[**get_payment_method_service**](PaymentApi.md#get_payment_method_service) | **GET** /payment/methods/{payment_method_id} | Get Payment Method
[**list_customer_mandates_service**](PaymentApi.md#list_customer_mandates_service) | **GET** /payment/mandates/customer/{customer_id} | List Customer Mandates
[**list_payment_configs_service**](PaymentApi.md#list_payment_configs_service) | **GET** /payment/config | List Payment Method Configs
[**list_payment_methods_service**](PaymentApi.md#list_payment_methods_service) | **GET** /payment/methods | List Payment Methods
[**update_payment_config_service**](PaymentApi.md#update_payment_config_service) | **PATCH** /payment/config/{service_id}/{payment_method_id} | Update Payment Method Config


# **create_mandate_checkout_service**
> MandatePublic create_mandate_checkout_service(mandate_checkout_create)

Create Mandate

Create a mandate for a customer without an order (e.g. SEPA, PayPal).

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.mandate_checkout_create import MandateCheckoutCreate
from tiru_pay_service_api.models.mandate_public import MandatePublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    mandate_checkout_create = tiru_pay_service_api.MandateCheckoutCreate() # MandateCheckoutCreate | 

    try:
        # Create Mandate
        api_response = api_instance.create_mandate_checkout_service(mandate_checkout_create)
        print("The response of PaymentApi->create_mandate_checkout_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->create_mandate_checkout_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mandate_checkout_create** | [**MandateCheckoutCreate**](MandateCheckoutCreate.md)|  | 

### Return type

[**MandatePublic**](MandatePublic.md)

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

# **create_payment_config_service**
> ServicePaymentMethodConfigPublic create_payment_config_service(service_payment_method_config_create)

Create Payment Method Config

Create a ServicePaymentMethodConfig for a service x payment method pair.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_payment_method_config_create import ServicePaymentMethodConfigCreate
from tiru_pay_service_api.models.service_payment_method_config_public import ServicePaymentMethodConfigPublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    service_payment_method_config_create = tiru_pay_service_api.ServicePaymentMethodConfigCreate() # ServicePaymentMethodConfigCreate | 

    try:
        # Create Payment Method Config
        api_response = api_instance.create_payment_config_service(service_payment_method_config_create)
        print("The response of PaymentApi->create_payment_config_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->create_payment_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_payment_method_config_create** | [**ServicePaymentMethodConfigCreate**](ServicePaymentMethodConfigCreate.md)|  | 

### Return type

[**ServicePaymentMethodConfigPublic**](ServicePaymentMethodConfigPublic.md)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_redirect_mandate_checkout_service**
> object create_redirect_mandate_checkout_service(payment_method_id, customer_id, service_id, completion_redirect_url=completion_redirect_url, optional_order_id=optional_order_id, optional_checkout_session_id=optional_checkout_session_id, mollie_credit_card_token=mollie_credit_card_token, payment_selection_data=payment_selection_data)

Create Redirect Mandate

Create a mandate for a customer without an order for a payment method that needs a redirect flow to create the mandate.

If the payment method is Mollie Credit Card, the mollie_credit_card_token must be provided.

This will create a payment with amount 0 and redirect the user to the payment provider to perform the payment which will create a payment.

If wanted, the optional_order_id can be set to link the mandate to an order afterward.
The customer must then be the one who pays for the order.
If the order is still in draft state, optional_payment_selection is to be provided along to complete the order using the newly created mandate.

Returns:
    The redirect URL to the payment provider.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payment_selection_data import PaymentSelectionData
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    payment_method_id = 'payment_method_id_example' # str | 
    customer_id = 'customer_id_example' # str | 
    service_id = 'service_id_example' # str | 
    completion_redirect_url = 'completion_redirect_url_example' # str |  (optional)
    optional_order_id = 'optional_order_id_example' # str |  (optional)
    optional_checkout_session_id = 'optional_checkout_session_id_example' # str |  (optional)
    mollie_credit_card_token = 'mollie_credit_card_token_example' # str |  (optional)
    payment_selection_data = tiru_pay_service_api.PaymentSelectionData() # PaymentSelectionData |  (optional)

    try:
        # Create Redirect Mandate
        api_response = api_instance.create_redirect_mandate_checkout_service(payment_method_id, customer_id, service_id, completion_redirect_url=completion_redirect_url, optional_order_id=optional_order_id, optional_checkout_session_id=optional_checkout_session_id, mollie_credit_card_token=mollie_credit_card_token, payment_selection_data=payment_selection_data)
        print("The response of PaymentApi->create_redirect_mandate_checkout_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->create_redirect_mandate_checkout_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_method_id** | **str**|  | 
 **customer_id** | **str**|  | 
 **service_id** | **str**|  | 
 **completion_redirect_url** | **str**|  | [optional] 
 **optional_order_id** | **str**|  | [optional] 
 **optional_checkout_session_id** | **str**|  | [optional] 
 **mollie_credit_card_token** | **str**|  | [optional] 
 **payment_selection_data** | [**PaymentSelectionData**](PaymentSelectionData.md)|  | [optional] 

### Return type

**object**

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

# **delete_payment_config_service**
> delete_payment_config_service(config_id)

Delete Payment Method Config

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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    config_id = 'config_id_example' # str | 

    try:
        # Delete Payment Method Config
        api_instance.delete_payment_config_service(config_id)
    except Exception as e:
        print("Exception when calling PaymentApi->delete_payment_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **config_id** | **str**|  | 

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

# **get_mandate**
> MandatePublic get_mandate(mandate_id)

Get Mandate

Get mandate by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.mandate_public import MandatePublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    mandate_id = 'mandate_id_example' # str | 

    try:
        # Get Mandate
        api_response = api_instance.get_mandate(mandate_id)
        print("The response of PaymentApi->get_mandate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->get_mandate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **mandate_id** | **str**|  | 

### Return type

[**MandatePublic**](MandatePublic.md)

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

# **get_payment_config_service**
> ServicePaymentMethodConfigPublic get_payment_config_service(service_id, payment_method_id, order_type)

Get Payment Method Config

Get the ServicePaymentMethodConfig for a service x payment method x order_type combination.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_type import OrderType
from tiru_pay_service_api.models.service_payment_method_config_public import ServicePaymentMethodConfigPublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    service_id = 'service_id_example' # str | 
    payment_method_id = 'payment_method_id_example' # str | 
    order_type = tiru_pay_service_api.OrderType() # OrderType | 

    try:
        # Get Payment Method Config
        api_response = api_instance.get_payment_config_service(service_id, payment_method_id, order_type)
        print("The response of PaymentApi->get_payment_config_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->get_payment_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **payment_method_id** | **str**|  | 
 **order_type** | [**OrderType**](.md)|  | 

### Return type

[**ServicePaymentMethodConfigPublic**](ServicePaymentMethodConfigPublic.md)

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

# **get_payment_method_service**
> PaymentMethodPublic get_payment_method_service(payment_method_id)

Get Payment Method

Get an active payment method by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payment_method_public import PaymentMethodPublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    payment_method_id = 'payment_method_id_example' # str | 

    try:
        # Get Payment Method
        api_response = api_instance.get_payment_method_service(payment_method_id)
        print("The response of PaymentApi->get_payment_method_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->get_payment_method_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **payment_method_id** | **str**|  | 

### Return type

[**PaymentMethodPublic**](PaymentMethodPublic.md)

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

# **list_customer_mandates_service**
> List[MandatePublic] list_customer_mandates_service(customer_id, service_id=service_id, mandate_status=mandate_status)

List Customer Mandates

Get all mandates for a customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.mandate_public import MandatePublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    customer_id = 'customer_id_example' # str | 
    service_id = 'service_id_example' # str |  (optional)
    mandate_status = tiru_pay_service_api.MandateStatus() # MandateStatus |  (optional)

    try:
        # List Customer Mandates
        api_response = api_instance.list_customer_mandates_service(customer_id, service_id=service_id, mandate_status=mandate_status)
        print("The response of PaymentApi->list_customer_mandates_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->list_customer_mandates_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **service_id** | **str**|  | [optional] 
 **mandate_status** | [**MandateStatus**](.md)|  | [optional] 

### Return type

[**List[MandatePublic]**](MandatePublic.md)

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

# **list_payment_configs_service**
> List[ServicePaymentMethodConfigPublic] list_payment_configs_service(service_id=service_id, payment_method_id=payment_method_id)

List Payment Method Configs

List ServicePaymentMethodConfig entries, optionally filtered by service or payment method.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.service_payment_method_config_public import ServicePaymentMethodConfigPublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    service_id = 'service_id_example' # str |  (optional)
    payment_method_id = 'payment_method_id_example' # str |  (optional)

    try:
        # List Payment Method Configs
        api_response = api_instance.list_payment_configs_service(service_id=service_id, payment_method_id=payment_method_id)
        print("The response of PaymentApi->list_payment_configs_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->list_payment_configs_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | [optional] 
 **payment_method_id** | **str**|  | [optional] 

### Return type

[**List[ServicePaymentMethodConfigPublic]**](ServicePaymentMethodConfigPublic.md)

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

# **list_payment_methods_service**
> List[PaymentMethodPublic] list_payment_methods_service(order_id=order_id, country_code=country_code, subscription_id=subscription_id, manual_capture_mode=manual_capture_mode)

List Payment Methods

Get all active payment methods.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.payment_method_public import PaymentMethodPublic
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    order_id = 'order_id_example' # str |  (optional)
    country_code = 'country_code_example' # str |  (optional)
    subscription_id = 'subscription_id_example' # str |  (optional)
    manual_capture_mode = False # bool |  (optional) (default to False)

    try:
        # List Payment Methods
        api_response = api_instance.list_payment_methods_service(order_id=order_id, country_code=country_code, subscription_id=subscription_id, manual_capture_mode=manual_capture_mode)
        print("The response of PaymentApi->list_payment_methods_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->list_payment_methods_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | [optional] 
 **country_code** | **str**|  | [optional] 
 **subscription_id** | **str**|  | [optional] 
 **manual_capture_mode** | **bool**|  | [optional] [default to False]

### Return type

[**List[PaymentMethodPublic]**](PaymentMethodPublic.md)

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

# **update_payment_config_service**
> ServicePaymentMethodConfigPublic update_payment_config_service(service_id, payment_method_id, order_type, service_payment_method_config_update)

Update Payment Method Config

Update an existing ServicePaymentMethodConfig.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_type import OrderType
from tiru_pay_service_api.models.service_payment_method_config_public import ServicePaymentMethodConfigPublic
from tiru_pay_service_api.models.service_payment_method_config_update import ServicePaymentMethodConfigUpdate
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
    api_instance = tiru_pay_service_api.PaymentApi(api_client)
    service_id = 'service_id_example' # str | 
    payment_method_id = 'payment_method_id_example' # str | 
    order_type = tiru_pay_service_api.OrderType() # OrderType | 
    service_payment_method_config_update = tiru_pay_service_api.ServicePaymentMethodConfigUpdate() # ServicePaymentMethodConfigUpdate | 

    try:
        # Update Payment Method Config
        api_response = api_instance.update_payment_config_service(service_id, payment_method_id, order_type, service_payment_method_config_update)
        print("The response of PaymentApi->update_payment_config_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling PaymentApi->update_payment_config_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | 
 **payment_method_id** | **str**|  | 
 **order_type** | [**OrderType**](.md)|  | 
 **service_payment_method_config_update** | [**ServicePaymentMethodConfigUpdate**](ServicePaymentMethodConfigUpdate.md)|  | 

### Return type

[**ServicePaymentMethodConfigPublic**](ServicePaymentMethodConfigPublic.md)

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

