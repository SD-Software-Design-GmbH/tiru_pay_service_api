# tiru_pay_service_api.CustomersApi

All URIs are relative to *http://host.docker.internal:8100/service*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_customer_service**](CustomersApi.md#create_customer_service) | **POST** /customers/ | Create Customer
[**delete_customer_service**](CustomersApi.md#delete_customer_service) | **DELETE** /customers/{customer_id} | Delete Customer
[**get_customer_service**](CustomersApi.md#get_customer_service) | **GET** /customers/{customer_id} | Get Customer By Id
[**get_customer_trial_eligibility_service**](CustomersApi.md#get_customer_trial_eligibility_service) | **GET** /customers/{customer_id}/trial-eligibility | Check Trial Eligibility
[**get_customers_service**](CustomersApi.md#get_customers_service) | **GET** /customers/ | Get Customers
[**get_features_for_customer_service**](CustomersApi.md#get_features_for_customer_service) | **GET** /customers/{customer_id}/features | Get The Features Of This Customer
[**get_features_for_customers_service**](CustomersApi.md#get_features_for_customers_service) | **GET** /customers/features | Get The Features Of Many Customers
[**get_users_for_customer_service**](CustomersApi.md#get_users_for_customer_service) | **GET** /customers/{customer_id}/users | Get The Users For This Customer
[**update_customer_service**](CustomersApi.md#update_customer_service) | **PUT** /customers/{customer_id} | Update Customer


# **create_customer_service**
> CustomerPublic create_customer_service(customer_create)

Create Customer

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.customer_create import CustomerCreate
from tiru_pay_service_api.models.customer_public import CustomerPublic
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_create = tiru_pay_service_api.CustomerCreate() # CustomerCreate | 

    try:
        # Create Customer
        api_response = api_instance.create_customer_service(customer_create)
        print("The response of CustomersApi->create_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->create_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_create** | [**CustomerCreate**](CustomerCreate.md)|  | 

### Return type

[**CustomerPublic**](CustomerPublic.md)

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

# **delete_customer_service**
> Dict[str, Optional[object]] delete_customer_service(customer_id)

Delete Customer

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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Delete Customer
        api_response = api_instance.delete_customer_service(customer_id)
        print("The response of CustomersApi->delete_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->delete_customer_service: %s\n" % e)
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

# **get_customer_service**
> CustomerPaidStatusPublic get_customer_service(customer_id)

Get Customer By Id

Get one customer.

Services and admins also see whether the customer pays: `has_paid_subscription` while they pay for a running
subscription outside a trial and the free tier, `has_paid_order` once they have paid for an order outside a trial
and the free tier. Orders and subscriptions paid by someone else count for the one who pays.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.customer_paid_status_public import CustomerPaidStatusPublic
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Get Customer By Id
        api_response = api_instance.get_customer_service(customer_id)
        print("The response of CustomersApi->get_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

[**CustomerPaidStatusPublic**](CustomerPaidStatusPublic.md)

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

# **get_customer_trial_eligibility_service**
> TrialEligibility get_customer_trial_eligibility_service(customer_id, article_id)

Check Trial Eligibility

Check whether a customer can start a Trial of an article.

Use it to decide whether to offer a "try for free" option. If not, the reason tells why:
the article offers no Trial, the customer already holds a paid plan of the article's category,
or the customer already used the one Trial of the category.

Args:
    customer_id (str): The customer.
    session (Session): Database session.
    principal (CachedUserSchema): The calling user or service.
    scope_service_ids (list[str] | None): Services the principal may read.
    article_id (str): The article the customer would start a Trial of.

Returns:
    TrialEligibility: Whether the customer can start the Trial, and why not.

Raises:
    HTTPException: 404 if the customer does not exist or is not visible to the principal.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.trial_eligibility import TrialEligibility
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_id = 'customer_id_example' # str | 
    article_id = 'article_id_example' # str | The article the customer would start a Trial of.

    try:
        # Check Trial Eligibility
        api_response = api_instance.get_customer_trial_eligibility_service(customer_id, article_id)
        print("The response of CustomersApi->get_customer_trial_eligibility_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_customer_trial_eligibility_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **article_id** | **str**| The article the customer would start a Trial of. | 

### Return type

[**TrialEligibility**](TrialEligibility.md)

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

# **get_customers_service**
> PaginatedResultCustomerPaidStatusPublic get_customers_service(service_id=service_id, search=search, offset=offset, limit=limit, testmode=testmode, has_paid_subscription=has_paid_subscription, has_paid_order=has_paid_order)

Get Customers

List customers for your services or one service.

Each customer says whether they pay: `has_paid_subscription` while they pay for a running subscription outside a
trial and the free tier, `has_paid_order` once they have paid for an order outside a trial and the free tier.
Orders and subscriptions paid by someone else count for the one who pays.

Args:
    session: Database session
    principal: Logged in user
    service_ids: Your scoped service_ids
    service_id: Optional service ID to filter by
    search: Optional search filter
    offset: Pagination offset
    limit: Pagination limit
    testmode: ADMIN/SUPERADMIN only - explicit override of the default
        live-only view
    has_paid_subscription: Only customers who do (true) or don't (false) pay for a running subscription
    has_paid_order: Only customers who have (true) or haven't (false) paid for an order

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.paginated_result_customer_paid_status_public import PaginatedResultCustomerPaidStatusPublic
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    service_id = 'service_id_example' # str |  (optional)
    search = 'search_example' # str |  (optional)
    offset = 0 # int | Pagination offset (optional) (default to 0)
    limit = 100 # int | Pagination limit (optional) (default to 100)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live customers explicitly. Ignored for other roles. (optional)
    has_paid_subscription = True # bool | true: only customers who pay for a running subscription that is neither in a trial nor on a free tier, false: only the others. (optional)
    has_paid_order = True # bool | true: only customers who have paid for an order that is neither a trial nor a free tier, false: only the others. (optional)

    try:
        # Get Customers
        api_response = api_instance.get_customers_service(service_id=service_id, search=search, offset=offset, limit=limit, testmode=testmode, has_paid_subscription=has_paid_subscription, has_paid_order=has_paid_order)
        print("The response of CustomersApi->get_customers_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_customers_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | [optional] 
 **search** | **str**|  | [optional] 
 **offset** | **int**| Pagination offset | [optional] [default to 0]
 **limit** | **int**| Pagination limit | [optional] [default to 100]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live customers explicitly. Ignored for other roles. | [optional] 
 **has_paid_subscription** | **bool**| true: only customers who pay for a running subscription that is neither in a trial nor on a free tier, false: only the others. | [optional] 
 **has_paid_order** | **bool**| true: only customers who have paid for an order that is neither a trial nor a free tier, false: only the others. | [optional] 

### Return type

[**PaginatedResultCustomerPaidStatusPublic**](PaginatedResultCustomerPaidStatusPublic.md)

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

# **get_features_for_customer_service**
> List[FeatureAssignmentPublicFilled] get_features_for_customer_service(customer_id)

Get The Features Of This Customer

Returns the current features of this customer.

Args:
    customer_id (str): The customer id
    session (Session): The session
    principal: The principal
    scope_service_ids (Optional[list[str]]): The service_ids

Returns:
    A list of FeatureAssignmentPublicFilled which contains the current value of this feature for the customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.feature_assignment_public_filled import FeatureAssignmentPublicFilled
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Get The Features Of This Customer
        api_response = api_instance.get_features_for_customer_service(customer_id)
        print("The response of CustomersApi->get_features_for_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_features_for_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

[**List[FeatureAssignmentPublicFilled]**](FeatureAssignmentPublicFilled.md)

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

# **get_features_for_customers_service**
> CustomerFeaturesBatch get_features_for_customers_service(service_id=service_id, updated_since=updated_since, offset=offset, limit=limit, testmode=testmode)

Get The Features Of Many Customers

Returns the current features of many customers at once, up to 10000 customers per page.

Customers are ordered from oldest to newest, so new customers are added to the
last page and earlier pages stay stable. Use `offset` and `limit` to page through
the result and `count` to know how many customers there are in total. Customers
without features are included with an empty list. Each referenced feature is
described once in `features`.

Pass `updated_since` to only receive customers whose features changed since your
last sync, including customers who lost features.

This endpoint is meant for an initial or recovery sync, not for polling. To keep
features up to date, listen for the `customer_updated` webhook and reload that
customer's features.

Args:
    session: The session
    principal: The principal
    scope_service_ids: The service_ids the principal may access
    service_id: Optional service ID to filter by
    updated_since: Optional lower bound for the last feature change
    offset: Pagination offset
    limit: Pagination limit
    testmode: ADMIN/SUPERADMIN only - explicit override of the default
        live-only view

Returns:
    CustomerFeaturesBatch: The page of customers with their features.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.customer_features_batch import CustomerFeaturesBatch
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    service_id = 'service_id_example' # str |  (optional)
    updated_since = '2013-10-20T19:20:30+01:00' # datetime | Only return customers whose features changed at or after this time (optional)
    offset = 0 # int | Number of customers to skip (optional) (default to 0)
    limit = 10000 # int | Maximum number of customers to return (optional) (default to 10000)
    testmode = True # bool | ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live customers explicitly. Ignored for other roles. (optional)

    try:
        # Get The Features Of Many Customers
        api_response = api_instance.get_features_for_customers_service(service_id=service_id, updated_since=updated_since, offset=offset, limit=limit, testmode=testmode)
        print("The response of CustomersApi->get_features_for_customers_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_features_for_customers_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_id** | **str**|  | [optional] 
 **updated_since** | **datetime**| Only return customers whose features changed at or after this time | [optional] 
 **offset** | **int**| Number of customers to skip | [optional] [default to 0]
 **limit** | **int**| Maximum number of customers to return | [optional] [default to 10000]
 **testmode** | **bool**| ADMIN/SUPERADMIN only: overrides the default live-only view to show testmode or live customers explicitly. Ignored for other roles. | [optional] 

### Return type

[**CustomerFeaturesBatch**](CustomerFeaturesBatch.md)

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

# **get_users_for_customer_service**
> List[UserBase] get_users_for_customer_service(customer_id)

Get The Users For This Customer

Returns the users of this customer.

Args:
    customer_id (str): The customer id
    session (Session): The session
    principal: The principal / logged in user
    scope_service_ids (Optional[list[str]]): The service_ids this principal belongs to

Returns:
    A list of UserPublic which contains the users of this customer.

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.user_base import UserBase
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_id = 'customer_id_example' # str | 

    try:
        # Get The Users For This Customer
        api_response = api_instance.get_users_for_customer_service(customer_id)
        print("The response of CustomersApi->get_users_for_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->get_users_for_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 

### Return type

[**List[UserBase]**](UserBase.md)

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

# **update_customer_service**
> CustomerPublic update_customer_service(customer_id, customer_update)

Update Customer

### Example

* OAuth Authentication (OAuth2PasswordBearer):

```python
import tiru_pay_service_api
from tiru_pay_service_api.models.customer_public import CustomerPublic
from tiru_pay_service_api.models.customer_update import CustomerUpdate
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
    api_instance = tiru_pay_service_api.CustomersApi(api_client)
    customer_id = 'customer_id_example' # str | 
    customer_update = tiru_pay_service_api.CustomerUpdate() # CustomerUpdate | 

    try:
        # Update Customer
        api_response = api_instance.update_customer_service(customer_id, customer_update)
        print("The response of CustomersApi->update_customer_service:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CustomersApi->update_customer_service: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **customer_id** | **str**|  | 
 **customer_update** | [**CustomerUpdate**](CustomerUpdate.md)|  | 

### Return type

[**CustomerPublic**](CustomerPublic.md)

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

