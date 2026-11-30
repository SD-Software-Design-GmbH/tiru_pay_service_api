# tiru_pay_service_api.OrdersApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**apply_coupon_service**](OrdersApi.md#apply_coupon_service) | **POST** /orders/{order_id}/apply/{code} | Apply Code On Order
[**cancel_capture_service**](OrdersApi.md#cancel_capture_service) | **POST** /orders/{order_id}/cancel_capture | Cancel Capture Of Order
[**cancel_order_service**](OrdersApi.md#cancel_order_service) | **POST** /orders/{order_id}/cancel | Cancel Order
[**capture_order_service**](OrdersApi.md#capture_order_service) | **POST** /orders/{order_id}/capture | Capture Order
[**create_checkout_session_service**](OrdersApi.md#create_checkout_session_service) | **POST** /orders/{order_id}/checkout-session | Create Checkout Session
[**create_order_position_service**](OrdersApi.md#create_order_position_service) | **POST** /orders/{order_id}/positions | Create Order Position
[**create_order_service**](OrdersApi.md#create_order_service) | **POST** /orders/ | Create Order
[**delete_order_position_service**](OrdersApi.md#delete_order_position_service) | **DELETE** /orders/{order_id}/positions/{position_id} | Delete Order Position
[**finalize_order_service**](OrdersApi.md#finalize_order_service) | **POST** /orders/{order_id}/finalize | Finalize Order
[**generate_offer_pdf_service**](OrdersApi.md#generate_offer_pdf_service) | **GET** /orders/{order_id}/offer-pdf | Generate Offer Pdf
[**get_invoice_pdf_service**](OrdersApi.md#get_invoice_pdf_service) | **GET** /orders/{order_id}/invoice-pdf | Get Invoice Pdf
[**get_invoice_status_service**](OrdersApi.md#get_invoice_status_service) | **GET** /orders/{order_id}/invoice-status | Get Invoice Status
[**get_latest_order_for_subscription_service**](OrdersApi.md#get_latest_order_for_subscription_service) | **GET** /orders/subscription/latest | Get Latest Order For Subscription
[**get_order_by_id_service**](OrdersApi.md#get_order_by_id_service) | **GET** /orders/{order_id} | Get Order By Id
[**get_order_by_number_service**](OrdersApi.md#get_order_by_number_service) | **GET** /orders/number/{order_number} | Get Order By Number
[**get_order_feature_log_service**](OrdersApi.md#get_order_feature_log_service) | **GET** /orders/{order_id}/feature-logs/{log_id} | Get Order Feature Log
[**get_order_feature_logs_service**](OrdersApi.md#get_order_feature_logs_service) | **GET** /orders/{order_id}/feature-logs | Get Order Feature Logs
[**get_order_positions_service**](OrdersApi.md#get_order_positions_service) | **GET** /orders/{order_id}/positions | Get Order Positions
[**get_orders_service**](OrdersApi.md#get_orders_service) | **GET** /orders/ | Get Orders
[**link_customer_to_order_service**](OrdersApi.md#link_customer_to_order_service) | **PATCH** /orders/{order_id}/customer | Link Customer To Order
[**set_order_paying_customer_service**](OrdersApi.md#set_order_paying_customer_service) | **PATCH** /orders/{order_id}/paying-customer | Set Paying Customer Of Order
[**unapply_coupon_service**](OrdersApi.md#unapply_coupon_service) | **DELETE** /orders/{order_id}/unapply/{code_type} | Unapply Code On Order
[**update_order_country_service**](OrdersApi.md#update_order_country_service) | **PATCH** /orders/{order_id}/country | Update Order Country
[**update_order_position_service**](OrdersApi.md#update_order_position_service) | **PUT** /orders/{order_id}/positions/{position_id} | Update Order Position


# **apply_coupon_service**
> OrderApplyCodeResponse apply_coupon_service(code, order_id, order_position_sort_order=order_position_sort_order)

Apply Code On Order

Apply a coupon or referral code to a draft order.

The code type is detected automatically. Each type
is applied independently - a coupon and a referral code may both be
applied to the same order without conflicting.

Args:
    order_id: The ID of the order to apply the code to (must be in draft state).
    code: The coupon or referral code to apply.
    session: Database session
    principal: User principal
    scope_service_ids: Services of the user

Returns:
    The order with the code applied, plus the detected code_type.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_apply_code_response import OrderApplyCodeResponse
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    code = 'code_example' # str | 
    order_id = 'order_id_example' # str | 
    order_position_sort_order = tiru_pay_service_api.OrderPositionSortOrder() # OrderPositionSortOrder |  (optional)

    try:
        # Apply Code On Order
        api_response = api_instance.apply_coupon_service(code, order_id, order_position_sort_order=order_position_sort_order)
        print("The response of OrdersApi->apply_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->apply_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **code** | **str**|  | 
 **order_id** | **str**|  | 
 **order_position_sort_order** | [**OrderPositionSortOrder**](.md)|  | [optional] 

### Return type

[**OrderApplyCodeResponse**](OrderApplyCodeResponse.md)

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

# **cancel_capture_service**
> OrderPublic cancel_capture_service(order_id)

Cancel Capture Of Order

Cancels an capture of an order that is in manual capture status

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Cancel Capture Of Order
        api_response = api_instance.cancel_capture_service(order_id)
        print("The response of OrdersApi->cancel_capture_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->cancel_capture_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **cancel_order_service**
> OrderPublic cancel_order_service(order_id)

Cancel Order

Cancel an order.

Works on DRAFT, PENDING, FAILED, and DUNNING orders. For FAILED/DUNNING, this is
a final write-off.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Cancel Order
        api_response = api_instance.cancel_order_service(order_id)
        print("The response of OrdersApi->cancel_order_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->cancel_order_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **capture_order_service**
> OrderPublic capture_order_service(order_id)

Capture Order

Capture an order that is in manual capture status

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Capture Order
        api_response = api_instance.capture_order_service(order_id)
        print("The response of OrdersApi->capture_order_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->capture_order_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **create_checkout_session_service**
> CheckoutSessionPublic create_checkout_session_service(order_id, checkout_session_create)

Create Checkout Session

Create a checkout session for an order.

The checkout session stores service-controlled payment parameters that
the user should not set directly. The returned session_id is passed
to the user who includes it when finalizing the order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.checkout_session_create import CheckoutSessionCreate
from tiru_pay_service_api.models.checkout_session_public import CheckoutSessionPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    checkout_session_create = tiru_pay_service_api.CheckoutSessionCreate() # CheckoutSessionCreate | 

    try:
        # Create Checkout Session
        api_response = api_instance.create_checkout_session_service(order_id, checkout_session_create)
        print("The response of OrdersApi->create_checkout_session_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->create_checkout_session_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **checkout_session_create** | [**CheckoutSessionCreate**](CheckoutSessionCreate.md)|  | 

### Return type

[**CheckoutSessionPublic**](CheckoutSessionPublic.md)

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

# **create_order_position_service**
> OrderPositionPublic create_order_position_service(order_id, order_position_create)

Create Order Position

Create a new order position for a given order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_position_create import OrderPositionCreate
from tiru_pay_service_api.models.order_position_public import OrderPositionPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    order_position_create = tiru_pay_service_api.OrderPositionCreate() # OrderPositionCreate | 

    try:
        # Create Order Position
        api_response = api_instance.create_order_position_service(order_id, order_position_create)
        print("The response of OrdersApi->create_order_position_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->create_order_position_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **order_position_create** | [**OrderPositionCreate**](OrderPositionCreate.md)|  | 

### Return type

[**OrderPositionPublic**](OrderPositionPublic.md)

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

# **create_order_service**
> OrderPublic create_order_service(order_create, testmode=testmode)

Create Order

Create new order.

testmode can to be sent for orders with no customer set yet (else testmode=False). Can only be set by admins, service users pass their testmode to the new order.
Completely ignored for orders with customers, where the customer defines the testmode of the order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_create import OrderCreate
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_create = tiru_pay_service_api.OrderCreate() # OrderCreate | 
    testmode = True # bool |  (optional)

    try:
        # Create Order
        api_response = api_instance.create_order_service(order_create, testmode=testmode)
        print("The response of OrdersApi->create_order_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->create_order_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_create** | [**OrderCreate**](OrderCreate.md)|  | 
 **testmode** | **bool**|  | [optional] 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **delete_order_position_service**
> object delete_order_position_service(order_id, position_id)

Delete Order Position

Delete an existing order position for a given order.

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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    position_id = 'position_id_example' # str | 

    try:
        # Delete Order Position
        api_response = api_instance.delete_order_position_service(order_id, position_id)
        print("The response of OrdersApi->delete_order_position_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->delete_order_position_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **position_id** | **str**|  | 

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

# **finalize_order_service**
> finalize_order_service(order_id, payment_selection_data, redirect=redirect)

Finalize Order

Finalize existing order. Redirects to partner checkout or final redirect URL.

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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    payment_selection_data = tiru_pay_service_api.PaymentSelectionData() # PaymentSelectionData | 
    redirect = True # bool |  (optional) (default to True)

    try:
        # Finalize Order
        api_instance.finalize_order_service(order_id, payment_selection_data, redirect=redirect)
    except Exception as e:
        print("Exception when calling OrdersApi->finalize_order_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **payment_selection_data** | [**PaymentSelectionData**](PaymentSelectionData.md)|  | 
 **redirect** | **bool**|  | [optional] [default to True]

### Return type

void (empty response body)

### Authorization

[OAuth2PasswordBearer](../README.md#OAuth2PasswordBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**307** | Successful Response |  -  |
**404** | Not found |  -  |
**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generate_offer_pdf_service**
> object generate_offer_pdf_service(order_id)

Generate Offer Pdf

Generate an offer PDF for a draft order.

Creates a temporary offer in the external invoicing system, fetches the PDF,
and deletes the offer afterwards. The order remains in DRAFT status in TiruPay.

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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Generate Offer Pdf
        api_response = api_instance.generate_offer_pdf_service(order_id)
        print("The response of OrdersApi->generate_offer_pdf_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->generate_offer_pdf_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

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

# **get_invoice_pdf_service**
> object get_invoice_pdf_service(order_id, external_invoice_id)

Get Invoice Pdf

Show the invoice PDF from the external invoicing provider.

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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    external_invoice_id = 'external_invoice_id_example' # str | The external invoice ID (from the invoicing provider)

    try:
        # Get Invoice Pdf
        api_response = api_instance.get_invoice_pdf_service(order_id, external_invoice_id)
        print("The response of OrdersApi->get_invoice_pdf_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_invoice_pdf_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **external_invoice_id** | **str**| The external invoice ID (from the invoicing provider) | 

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

# **get_invoice_status_service**
> InvoiceStatusResult get_invoice_status_service(order_id, external_invoice_id)

Get Invoice Status

Get the status of an invoice from the external invoicing provider.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.invoice_status_result import InvoiceStatusResult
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    external_invoice_id = 'external_invoice_id_example' # str | The external invoice ID (from the invoicing provider)

    try:
        # Get Invoice Status
        api_response = api_instance.get_invoice_status_service(order_id, external_invoice_id)
        print("The response of OrdersApi->get_invoice_status_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_invoice_status_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **external_invoice_id** | **str**| The external invoice ID (from the invoicing provider) | 

### Return type

[**InvoiceStatusResult**](InvoiceStatusResult.md)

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

# **get_latest_order_for_subscription_service**
> PaginatedResultOrderPublic get_latest_order_for_subscription_service(subscription_id=subscription_id, article_id=article_id, article_extension_id=article_extension_id, offset=offset, limit=limit, testmode=testmode)

Get Latest Order For Subscription

Get the most recent order per subscription, filtered by exactly one of article_id or
article_extension_id (exactly one is required).

Without a subscription_id filter this returns one entry per subscription the caller can access,
each being the latest order for that subscription. The result contains more than one entry only
when the requested article allows multiple concurrent active subscriptions AND the customer
actually holds several of them.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_order_public import PaginatedResultOrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    subscription_id = 'subscription_id_example' # str |  (optional)
    article_id = 'article_id_example' # str |  (optional)
    article_extension_id = 'article_extension_id_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live orders explicitly. Ignored for other roles. (optional)

    try:
        # Get Latest Order For Subscription
        api_response = api_instance.get_latest_order_for_subscription_service(subscription_id=subscription_id, article_id=article_id, article_extension_id=article_extension_id, offset=offset, limit=limit, testmode=testmode)
        print("The response of OrdersApi->get_latest_order_for_subscription_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_latest_order_for_subscription_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | [optional] 
 **article_id** | **str**|  | [optional] 
 **article_extension_id** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live orders explicitly. Ignored for other roles. | [optional] 

### Return type

[**PaginatedResultOrderPublic**](PaginatedResultOrderPublic.md)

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

# **get_order_by_id_service**
> OrderPublic get_order_by_id_service(order_id)

Get Order By Id

Get order by ID.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Get Order By Id
        api_response = api_instance.get_order_by_id_service(order_id)
        print("The response of OrdersApi->get_order_by_id_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_order_by_id_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **get_order_by_number_service**
> OrderPublic get_order_by_number_service(order_number)

Get Order By Number

Get order by number.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_number = 'order_number_example' # str | 

    try:
        # Get Order By Number
        api_response = api_instance.get_order_by_number_service(order_number)
        print("The response of OrdersApi->get_order_by_number_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_order_by_number_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_number** | **str**|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **get_order_feature_log_service**
> OrderFeatureLogPublic get_order_feature_log_service(order_id, log_id)

Get Order Feature Log

Get a specific feature log for a given order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_feature_log_public import OrderFeatureLogPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    log_id = 'log_id_example' # str | 

    try:
        # Get Order Feature Log
        api_response = api_instance.get_order_feature_log_service(order_id, log_id)
        print("The response of OrdersApi->get_order_feature_log_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_order_feature_log_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **log_id** | **str**|  | 

### Return type

[**OrderFeatureLogPublic**](OrderFeatureLogPublic.md)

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

# **get_order_feature_logs_service**
> List[OrderFeatureLogPublic] get_order_feature_logs_service(order_id)

Get Order Feature Logs

Get feature logs for a given order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_feature_log_public import OrderFeatureLogPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Get Order Feature Logs
        api_response = api_instance.get_order_feature_logs_service(order_id)
        print("The response of OrdersApi->get_order_feature_logs_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_order_feature_logs_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

### Return type

[**List[OrderFeatureLogPublic]**](OrderFeatureLogPublic.md)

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

# **get_order_positions_service**
> List[OrderPositionPublic] get_order_positions_service(order_id)

Get Order Positions

Get order positions for a given order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_position_public import OrderPositionPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 

    try:
        # Get Order Positions
        api_response = api_instance.get_order_positions_service(order_id)
        print("The response of OrdersApi->get_order_positions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_order_positions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 

### Return type

[**List[OrderPositionPublic]**](OrderPositionPublic.md)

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

# **get_orders_service**
> PaginatedResultOrderPublic get_orders_service(service_ids=service_ids, customer_id=customer_id, subscription_id=subscription_id, article_category_id=article_category_id, article_id=article_id, article_extension_id=article_extension_id, search=search, include_paid_for=include_paid_for, order_status=order_status, is_trial=is_trial, is_free_tier=is_free_tier, is_paid=is_paid, offset=offset, limit=limit, testmode=testmode)

Get Orders

List orders with pagination.

Can optionally be filtered by service, customer, subscription, article category, article, article extension, search term, order status, and whether an order is a trial, a free tier or paid (`is_trial`, `is_free_tier`, `is_paid`).

An order is paid when it is neither a trial nor a free tier. A coupon does not change that: an order discounted to 0 is still a paid order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_status import OrderStatus
from tiru_pay_service_api.models.paginated_result_order_public import PaginatedResultOrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    customer_id = 'customer_id_example' # str |  (optional)
    subscription_id = 'subscription_id_example' # str |  (optional)
    article_category_id = 'article_category_id_example' # str |  (optional)
    article_id = 'article_id_example' # str |  (optional)
    article_extension_id = 'article_extension_id_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    include_paid_for = False # bool | With customer_id, also list orders this customer pays for (optional) (default to False)
    order_status = [tiru_pay_service_api.OrderStatus()] # List[OrderStatus] | Filter by order status (optional)
    is_trial = True # bool | true: only trial orders, false: only the others (optional)
    is_free_tier = True # bool | true: only orders of a free tier, false: only the others (optional)
    is_paid = True # bool | true: only paid orders (neither a trial nor a free tier), false: only trial and free tier orders (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live orders explicitly. Ignored for other roles. (optional)

    try:
        # Get Orders
        api_response = api_instance.get_orders_service(service_ids=service_ids, customer_id=customer_id, subscription_id=subscription_id, article_category_id=article_category_id, article_id=article_id, article_extension_id=article_extension_id, search=search, include_paid_for=include_paid_for, order_status=order_status, is_trial=is_trial, is_free_tier=is_free_tier, is_paid=is_paid, offset=offset, limit=limit, testmode=testmode)
        print("The response of OrdersApi->get_orders_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_orders_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **customer_id** | **str**|  | [optional] 
 **subscription_id** | **str**|  | [optional] 
 **article_category_id** | **str**|  | [optional] 
 **article_id** | **str**|  | [optional] 
 **article_extension_id** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **include_paid_for** | **bool**| With customer_id, also list orders this customer pays for | [optional] [default to False]
 **order_status** | [**List[OrderStatus]**](OrderStatus.md)| Filter by order status | [optional] 
 **is_trial** | **bool**| true: only trial orders, false: only the others | [optional] 
 **is_free_tier** | **bool**| true: only orders of a free tier, false: only the others | [optional] 
 **is_paid** | **bool**| true: only paid orders (neither a trial nor a free tier), false: only trial and free tier orders | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live orders explicitly. Ignored for other roles. | [optional] 

### Return type

[**PaginatedResultOrderPublic**](PaginatedResultOrderPublic.md)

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

# **link_customer_to_order_service**
> OrderPublic link_customer_to_order_service(order_id, order_link_customer)

Link Customer To Order

Link a customer to a draft order that has none, keeping any existing
country_code override and repricing positions against the resulting
country.

Args:
    order_id: The ID of the order to link the customer to (must be in draft state).
    body: The customer to link.
    session: Database session
    principal: User principal
    scope_service_ids: Services of the user

Returns:
    The order with the customer linked.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_link_customer import OrderLinkCustomer
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    order_link_customer = tiru_pay_service_api.OrderLinkCustomer() # OrderLinkCustomer | 

    try:
        # Link Customer To Order
        api_response = api_instance.link_customer_to_order_service(order_id, order_link_customer)
        print("The response of OrdersApi->link_customer_to_order_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->link_customer_to_order_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **order_link_customer** | [**OrderLinkCustomer**](OrderLinkCustomer.md)|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **set_order_paying_customer_service**
> OrderPublic set_order_paying_customer_service(order_id, order_set_paying_customer)

Set Paying Customer Of Order

Set who pays a draft order.

The order's customer gets the features. The paying customer pays, gets the invoice
and completes the checkout. Positions are repriced for the paying customer's country.

Args:
    order_id: The ID of the order (must be in draft state).
    body: The paying customer.
    session: Database session
    principal: User principal
    scope_service_ids: Services of the user

Returns:
    The order with the paying customer set.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_public import OrderPublic
from tiru_pay_service_api.models.order_set_paying_customer import OrderSetPayingCustomer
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    order_set_paying_customer = tiru_pay_service_api.OrderSetPayingCustomer() # OrderSetPayingCustomer | 

    try:
        # Set Paying Customer Of Order
        api_response = api_instance.set_order_paying_customer_service(order_id, order_set_paying_customer)
        print("The response of OrdersApi->set_order_paying_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->set_order_paying_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **order_set_paying_customer** | [**OrderSetPayingCustomer**](OrderSetPayingCustomer.md)|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **unapply_coupon_service**
> OrderPublic unapply_coupon_service(order_id, code_type)

Unapply Code On Order

Removes the applied coupon or referral code of the given type from the draft order.

A coupon and a referral code may coexist independently on one order, so
the type to remove must be specified explicitly.

Args:
    order_id: The ID of the order to remove the code from (must be in draft state).
    code_type: Which applied code type to remove ("coupon" or "referral").
    session: Database session
    principal: User principal
    scope_service_ids: Services of the user

Returns:
    The order with the code removed.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.code_type import CodeType
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    code_type = tiru_pay_service_api.CodeType() # CodeType | 

    try:
        # Unapply Code On Order
        api_response = api_instance.unapply_coupon_service(order_id, code_type)
        print("The response of OrdersApi->unapply_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->unapply_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **code_type** | [**CodeType**](.md)|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **update_order_country_service**
> OrderPublic update_order_country_service(order_id, order_country_update)

Update Order Country

Set/replace the tax-country override on a draft order and reprice its
positions against the new country.

Args:
    order_id: The ID of the order to update (must be in draft state).
    body: The country code to set, and whether to also sync currency_code
        to the new country's currency.
    session: Database session
    principal: User principal
    scope_service_ids: Services of the user

Returns:
    The order with the country updated.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_country_update import OrderCountryUpdate
from tiru_pay_service_api.models.order_public import OrderPublic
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    order_country_update = tiru_pay_service_api.OrderCountryUpdate() # OrderCountryUpdate | 

    try:
        # Update Order Country
        api_response = api_instance.update_order_country_service(order_id, order_country_update)
        print("The response of OrdersApi->update_order_country_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->update_order_country_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **order_country_update** | [**OrderCountryUpdate**](OrderCountryUpdate.md)|  | 

### Return type

[**OrderPublic**](OrderPublic.md)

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

# **update_order_position_service**
> OrderPositionPublic update_order_position_service(order_id, position_id, order_position_update)

Update Order Position

Update an existing order position for a given order.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.order_position_public import OrderPositionPublic
from tiru_pay_service_api.models.order_position_update import OrderPositionUpdate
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
    api_instance = tiru_pay_service_api.OrdersApi(api_client)
    order_id = 'order_id_example' # str | 
    position_id = 'position_id_example' # str | 
    order_position_update = tiru_pay_service_api.OrderPositionUpdate() # OrderPositionUpdate | 

    try:
        # Update Order Position
        api_response = api_instance.update_order_position_service(order_id, position_id, order_position_update)
        print("The response of OrdersApi->update_order_position_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->update_order_position_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **order_id** | **str**|  | 
 **position_id** | **str**|  | 
 **order_position_update** | [**OrderPositionUpdate**](OrderPositionUpdate.md)|  | 

### Return type

[**OrderPositionPublic**](OrderPositionPublic.md)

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

