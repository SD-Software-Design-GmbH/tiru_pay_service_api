# tiru_pay_service_api.SubscriptionsApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**cancel_subscription_change_service**](SubscriptionsApi.md#cancel_subscription_change_service) | **DELETE** /subscriptions/{subscription_id}/change | Cancel Pending Subscription Change
[**cancel_subscription_paying_customer_change_service**](SubscriptionsApi.md#cancel_subscription_paying_customer_change_service) | **DELETE** /subscriptions/{subscription_id}/paying-customer | Withdraw Paying Customer Change
[**cancel_subscription_service**](SubscriptionsApi.md#cancel_subscription_service) | **POST** /subscriptions/{subscription_id}/cancel | Cancel Subscription
[**change_subscription_paying_customer_service**](SubscriptionsApi.md#change_subscription_paying_customer_service) | **PATCH** /subscriptions/{subscription_id}/paying-customer | Change Paying Customer
[**change_subscription_service**](SubscriptionsApi.md#change_subscription_service) | **POST** /subscriptions/{subscription_id}/change | Change Subscription
[**end_subscription_trial_service**](SubscriptionsApi.md#end_subscription_trial_service) | **POST** /subscriptions/{subscription_id}/end-trial | End Trial
[**get_orders_of_subscription_service**](SubscriptionsApi.md#get_orders_of_subscription_service) | **GET** /subscriptions/{subscription_id}/orders | Get Orders Of Subscription
[**get_subscription_current_and_next_price_service**](SubscriptionsApi.md#get_subscription_current_and_next_price_service) | **GET** /subscriptions/{subscription_id}/price | Get Subscription Current And Next Price
[**get_subscription_service**](SubscriptionsApi.md#get_subscription_service) | **GET** /subscriptions/{subscription_id} | Get Subscription
[**list_subscriptions_service**](SubscriptionsApi.md#list_subscriptions_service) | **GET** /subscriptions/ | List Subscriptions
[**preview_subscription_change_service**](SubscriptionsApi.md#preview_subscription_change_service) | **POST** /subscriptions/{subscription_id}/change/preview | Preview Subscription Change
[**reactivate_subscription_service**](SubscriptionsApi.md#reactivate_subscription_service) | **POST** /subscriptions/{subscription_id}/reactivate | Reactivate Subscription
[**switch_subscription_coupon_service**](SubscriptionsApi.md#switch_subscription_coupon_service) | **PUT** /subscriptions/{subscription_id}/coupon | Switch Subscription Coupon
[**update_subscription_mandate_service**](SubscriptionsApi.md#update_subscription_mandate_service) | **PATCH** /subscriptions/{subscription_id}/mandate | Update Subscription Mandate
[**update_subscription_trial_service**](SubscriptionsApi.md#update_subscription_trial_service) | **PATCH** /subscriptions/{subscription_id}/trial | Change Trial End


# **cancel_subscription_change_service**
> cancel_subscription_change_service(subscription_id)

Cancel Pending Subscription Change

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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 

    try:
        # Cancel Pending Subscription Change
        api_instance.cancel_subscription_change_service(subscription_id)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->cancel_subscription_change_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 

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

# **cancel_subscription_paying_customer_change_service**
> cancel_subscription_paying_customer_change_service(subscription_id)

Withdraw Paying Customer Change

Withdraw a scheduled paying customer change. A scheduled plan change stays.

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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 

    try:
        # Withdraw Paying Customer Change
        api_instance.cancel_subscription_paying_customer_change_service(subscription_id)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->cancel_subscription_paying_customer_change_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 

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

# **cancel_subscription_service**
> SubscriptionPublic cancel_subscription_service(subscription_id, cancel_subscription_internal_request=cancel_subscription_internal_request)

Cancel Subscription

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.cancel_subscription_internal_request import CancelSubscriptionInternalRequest
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    cancel_subscription_internal_request = tiru_pay_service_api.CancelSubscriptionInternalRequest() # CancelSubscriptionInternalRequest |  (optional)

    try:
        # Cancel Subscription
        api_response = api_instance.cancel_subscription_service(subscription_id, cancel_subscription_internal_request=cancel_subscription_internal_request)
        print("The response of SubscriptionsApi->cancel_subscription_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->cancel_subscription_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **cancel_subscription_internal_request** | [**CancelSubscriptionInternalRequest**](CancelSubscriptionInternalRequest.md)|  | [optional] 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

# **change_subscription_paying_customer_service**
> SubscriptionPayingCustomerChangePublic change_subscription_paying_customer_service(subscription_id, subscription_change_paying_customer)

Change Paying Customer

Schedule a new paying customer for a subscription.

The subscription's customer keeps the features. From the next billing period on, the new
paying customer is charged with the given mandate, which must belong to it. Payments that
are already open stay with the current paying customer. Pass the subscription's own customer
to let them pay for themselves again. A cancellation of the subscription drops the scheduled change.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_change_paying_customer import SubscriptionChangePayingCustomer
from tiru_pay_service_api.models.subscription_paying_customer_change_public import SubscriptionPayingCustomerChangePublic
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    subscription_change_paying_customer = tiru_pay_service_api.SubscriptionChangePayingCustomer() # SubscriptionChangePayingCustomer | 

    try:
        # Change Paying Customer
        api_response = api_instance.change_subscription_paying_customer_service(subscription_id, subscription_change_paying_customer)
        print("The response of SubscriptionsApi->change_subscription_paying_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->change_subscription_paying_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **subscription_change_paying_customer** | [**SubscriptionChangePayingCustomer**](SubscriptionChangePayingCustomer.md)|  | 

### Return type

[**SubscriptionPayingCustomerChangePublic**](SubscriptionPayingCustomerChangePublic.md)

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

# **change_subscription_service**
> ResponseChangeSubscriptionService change_subscription_service(subscription_id, change_subscription_request)

Change Subscription

Change article for a subscription. Upgrades take effect immediately;
downgrades are scheduled for the end of the current billing period.

A coupon may be supplied to attach a new recurring coupon at the same time -
applied immediately on an upgrade, deferred until the change lands on a
downgrade.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.change_subscription_request import ChangeSubscriptionRequest
from tiru_pay_service_api.models.response_change_subscription_service import ResponseChangeSubscriptionService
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    change_subscription_request = tiru_pay_service_api.ChangeSubscriptionRequest() # ChangeSubscriptionRequest | 

    try:
        # Change Subscription
        api_response = api_instance.change_subscription_service(subscription_id, change_subscription_request)
        print("The response of SubscriptionsApi->change_subscription_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->change_subscription_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **change_subscription_request** | [**ChangeSubscriptionRequest**](ChangeSubscriptionRequest.md)|  | 

### Return type

[**ResponseChangeSubscriptionService**](ResponseChangeSubscriptionService.md)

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

# **end_subscription_trial_service**
> SubscriptionPublic end_subscription_trial_service(subscription_id)

End Trial

End the Trial of a subscription now.

What follows is the same as at the regular end of the Trial: either the subscription continues
as a paid plan and its first period is charged right away, or it ends and the customer moves
to the Free Tier. A cancelled Trial simply fast-forwarded to the next predefined state.

Args:
    subscription_id (str): The subscription in a Trial.
    session (Session): Database session.
    principal (CachedUserSchema): The calling user or service.
    scope_service_ids (list[str] | None): Services the principal may change.

Returns:
    Subscription: The subscription after the Trial ended.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 

    try:
        # End Trial
        api_response = api_instance.end_subscription_trial_service(subscription_id)
        print("The response of SubscriptionsApi->end_subscription_trial_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->end_subscription_trial_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

# **get_orders_of_subscription_service**
> PaginatedResultOrderPublic get_orders_of_subscription_service(subscription_id, offset=offset, limit=limit)

Get Orders Of Subscription

Fetches orders of subscription

Args:
    subscription_id: The subscription id
    session: SQLAlchemy session
    principal: User principal
    scope_service_ids: List of service ids in the current scope (None if all)
    offset: Number of items to skip
    limit: Number of items to return

Returns:
    PaginatedResult of orders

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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    offset = 0 # int |  (optional) (default to 0)
    limit = 100 # int |  (optional) (default to 100)

    try:
        # Get Orders Of Subscription
        api_response = api_instance.get_orders_of_subscription_service(subscription_id, offset=offset, limit=limit)
        print("The response of SubscriptionsApi->get_orders_of_subscription_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->get_orders_of_subscription_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **offset** | **int**|  | [optional] [default to 0]
 **limit** | **int**|  | [optional] [default to 100]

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

# **get_subscription_current_and_next_price_service**
> SubscriptionCurrentAndNextPriceSchema get_subscription_current_and_next_price_service(subscription_id)

Get Subscription Current And Next Price

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_current_and_next_price_schema import SubscriptionCurrentAndNextPriceSchema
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 

    try:
        # Get Subscription Current And Next Price
        api_response = api_instance.get_subscription_current_and_next_price_service(subscription_id)
        print("The response of SubscriptionsApi->get_subscription_current_and_next_price_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->get_subscription_current_and_next_price_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 

### Return type

[**SubscriptionCurrentAndNextPriceSchema**](SubscriptionCurrentAndNextPriceSchema.md)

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

# **get_subscription_service**
> SubscriptionPublic get_subscription_service(subscription_id)

Get Subscription

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 

    try:
        # Get Subscription
        api_response = api_instance.get_subscription_service(subscription_id)
        print("The response of SubscriptionsApi->get_subscription_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->get_subscription_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

# **list_subscriptions_service**
> PaginatedResultSubscriptionPublic list_subscriptions_service(service_ids=service_ids, customer_id=customer_id, subscription_status=subscription_status, search=search, article_category_ids=article_category_ids, article_ids=article_ids, is_trial=is_trial, is_free_tier=is_free_tier, is_paid=is_paid, offset=offset, limit=limit, testmode=testmode)

List Subscriptions

List subscriptions with pagination.

Can optionally be filtered by service, customer, status, a search term, and whether a subscription is in a trial, on a free tier or paid (`is_trial`, `is_free_tier`, `is_paid`). A subscription is paid when it is neither in a trial nor on a free tier.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_subscription_public import PaginatedResultSubscriptionPublic
from tiru_pay_service_api.models.subscription_status import SubscriptionStatus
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    service_ids = ['service_ids_example'] # List[str] |  (optional)
    customer_id = 'customer_id_example' # str |  (optional)
    subscription_status = [tiru_pay_service_api.SubscriptionStatus()] # List[SubscriptionStatus] |  (optional)
    search = 'search_example' # str | Search on subscription id/title and customer name/email/phone (optional)
    article_category_ids = ['article_category_ids_example'] # List[str] | Filter by article category ids (optional)
    article_ids = ['article_ids_example'] # List[str] | Filter by article ids (optional)
    is_trial = True # bool | true: only subscriptions in a trial, false: only the others (optional)
    is_free_tier = True # bool | true: only subscriptions on a free tier, false: only the others (optional)
    is_paid = True # bool | true: only paid subscriptions (neither in a trial nor on a free tier), false: only the others (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live subscriptions explicitly. Ignored for other roles. (optional)

    try:
        # List Subscriptions
        api_response = api_instance.list_subscriptions_service(service_ids=service_ids, customer_id=customer_id, subscription_status=subscription_status, search=search, article_category_ids=article_category_ids, article_ids=article_ids, is_trial=is_trial, is_free_tier=is_free_tier, is_paid=is_paid, offset=offset, limit=limit, testmode=testmode)
        print("The response of SubscriptionsApi->list_subscriptions_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->list_subscriptions_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_ids** | [**List[str]**](str.md)|  | [optional] 
 **customer_id** | **str**|  | [optional] 
 **subscription_status** | [**List[SubscriptionStatus]**](SubscriptionStatus.md)|  | [optional] 
 **search** | **str**| Search on subscription id/title and customer name/email/phone | [optional] 
 **article_category_ids** | [**List[str]**](str.md)| Filter by article category ids | [optional] 
 **article_ids** | [**List[str]**](str.md)| Filter by article ids | [optional] 
 **is_trial** | **bool**| true: only subscriptions in a trial, false: only the others | [optional] 
 **is_free_tier** | **bool**| true: only subscriptions on a free tier, false: only the others | [optional] 
 **is_paid** | **bool**| true: only paid subscriptions (neither in a trial nor on a free tier), false: only the others | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live subscriptions explicitly. Ignored for other roles. | [optional] 

### Return type

[**PaginatedResultSubscriptionPublic**](PaginatedResultSubscriptionPublic.md)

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

# **preview_subscription_change_service**
> SubscriptionChangePreviewResponse preview_subscription_change_service(subscription_id, subscription_change_preview_request)

Preview Subscription Change

Preview an up/downgrade and/or coupon change without applying anything.

Omit new_article_id to preview a coupon-only change; include it (with
new_extensions, if any) to preview an up/downgrade, optionally together
with a new coupon. Returns `possible: false` with `issues` describing why,
instead of an error, whenever the combination itself isn't valid.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_change_preview_request import SubscriptionChangePreviewRequest
from tiru_pay_service_api.models.subscription_change_preview_response import SubscriptionChangePreviewResponse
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    subscription_change_preview_request = tiru_pay_service_api.SubscriptionChangePreviewRequest() # SubscriptionChangePreviewRequest | 

    try:
        # Preview Subscription Change
        api_response = api_instance.preview_subscription_change_service(subscription_id, subscription_change_preview_request)
        print("The response of SubscriptionsApi->preview_subscription_change_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->preview_subscription_change_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **subscription_change_preview_request** | [**SubscriptionChangePreviewRequest**](SubscriptionChangePreviewRequest.md)|  | 

### Return type

[**SubscriptionChangePreviewResponse**](SubscriptionChangePreviewResponse.md)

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

# **reactivate_subscription_service**
> SubscriptionPublic reactivate_subscription_service(subscription_id)

Reactivate Subscription

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 

    try:
        # Reactivate Subscription
        api_response = api_instance.reactivate_subscription_service(subscription_id)
        print("The response of SubscriptionsApi->reactivate_subscription_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->reactivate_subscription_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

# **switch_subscription_coupon_service**
> SubscriptionPublic switch_subscription_coupon_service(subscription_id, switch_subscription_coupon_request)

Switch Subscription Coupon

Switch or remove a subscription's recurring coupon.

Takes effect at the next renewal - no proration or immediate charge, unlike
an up/downgrade. Emails the customer with the resulting next-renewal price.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
from tiru_pay_service_api.models.switch_subscription_coupon_request import SwitchSubscriptionCouponRequest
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    switch_subscription_coupon_request = tiru_pay_service_api.SwitchSubscriptionCouponRequest() # SwitchSubscriptionCouponRequest | 

    try:
        # Switch Subscription Coupon
        api_response = api_instance.switch_subscription_coupon_service(subscription_id, switch_subscription_coupon_request)
        print("The response of SubscriptionsApi->switch_subscription_coupon_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->switch_subscription_coupon_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **switch_subscription_coupon_request** | [**SwitchSubscriptionCouponRequest**](SwitchSubscriptionCouponRequest.md)|  | 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

# **update_subscription_mandate_service**
> SubscriptionPublic update_subscription_mandate_service(subscription_id, subscription_update_mandate)

Update Subscription Mandate

Switch the payment partner and method used for subscription renewals.

Requires a VALID or PENDING mandate for the new combination to already exist.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
from tiru_pay_service_api.models.subscription_update_mandate import SubscriptionUpdateMandate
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    subscription_update_mandate = tiru_pay_service_api.SubscriptionUpdateMandate() # SubscriptionUpdateMandate | 

    try:
        # Update Subscription Mandate
        api_response = api_instance.update_subscription_mandate_service(subscription_id, subscription_update_mandate)
        print("The response of SubscriptionsApi->update_subscription_mandate_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->update_subscription_mandate_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **subscription_update_mandate** | [**SubscriptionUpdateMandate**](SubscriptionUpdateMandate.md)|  | 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

# **update_subscription_trial_service**
> SubscriptionPublic update_subscription_trial_service(subscription_id, subscription_trial_update)

Change Trial End

Extend or shorten the Trial of a subscription, or let it run without end.

The new end must lie in the future; to end the Trial now, use end-trial. The customer is
reminded again before the new end.

Args:
    subscription_id (str): The subscription in a Trial.
    body (SubscriptionTrialUpdate): The new end of the Trial.
    session (Session): Database session.
    principal (CachedUserSchema): The calling user or service.
    scope_service_ids (list[str] | None): Services the principal may change.

Returns:
    Subscription: The subscription with its new Trial end.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.subscription_public import SubscriptionPublic
from tiru_pay_service_api.models.subscription_trial_update import SubscriptionTrialUpdate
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
    api_instance = tiru_pay_service_api.SubscriptionsApi(api_client)
    subscription_id = 'subscription_id_example' # str | 
    subscription_trial_update = tiru_pay_service_api.SubscriptionTrialUpdate() # SubscriptionTrialUpdate | 

    try:
        # Change Trial End
        api_response = api_instance.update_subscription_trial_service(subscription_id, subscription_trial_update)
        print("The response of SubscriptionsApi->update_subscription_trial_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SubscriptionsApi->update_subscription_trial_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **subscription_id** | **str**|  | 
 **subscription_trial_update** | [**SubscriptionTrialUpdate**](SubscriptionTrialUpdate.md)|  | 

### Return type

[**SubscriptionPublic**](SubscriptionPublic.md)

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

